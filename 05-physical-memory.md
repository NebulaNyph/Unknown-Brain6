# Physical history, retention and recall

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_m6_episodic_transport/transport_episodes.py`

SHA-256: `c2d73c05281dc000b6ab4dd82b8ea890b0f0fb4dabccd9a1f890afb913a8ef22`

```python
"""Local physical episode memory on the fresh native M5 organism.

Physical deviations, not assigned affect. Inspired by the user's original
embodied-mind distinction between observed bodily process and prediction
mismatch. This is an explicit digital history mechanism, NOT a biological
engrams claim, emotion or proof of consciousness.
"""
from copy import deepcopy
from math import exp,fsum,sqrt
from outcome_history import OutcomeHistory,signed_charge,context
from charge import POS
from native_motion import local_fuel_cue

RATE=.08
FLOOR=.01
WINDOW=3
DETAIL=.60
GIST=.25
CAP_DETAIL=8
CAP_GIST=16
FEES={'detail':.00002,'gist':.00001,'trace':.000002}
READ_FEE=.000005
RECENCY=60.

def physical(f,c,captured,nutrient_rows=(),previous=None):
    d=f.charge.densities
    q=signed_charge(f,c)
    scale=fsum(abs(v)*c.inside.get(k,0.) for k,v in d.items())
    m=f.maintenance.get(c.id)
    _,local_fuel=local_fuel_cue(f,c)
    previous=previous or {}
    return dict(usable_energy=c.energy,internal_fuel=c.inside.get('fuel',0.),
        fuel_uptake=captured.get('selective_uptake:fuel',0.),
        charge_fraction=q/scale if scale else 0.,
        damage=m.damage if m else 0.,boundary=c.boundary,
        paid_work=c.last_work,local_gap=captured.get('gap_charge_proxy',0.),
        local_exterior_visible_fuel=fsum(r[1] for r in local_fuel),
        nutrient_received=fsum(r['amount'] for r in nutrient_rows if r['kind']=='import'),
        nutrient_exported=fsum(r['amount'] for r in nutrient_rows if r['kind']=='export'),
        nutrient_work=fsum(r['paid'] for r in nutrient_rows),
        signal_received=captured.get('gap_received_amount_this_tick',0.),
        signal_receptor_work=captured.get('gap_paid_receptor_this_tick',0.),
        signal_transport_work=captured.get('gap_paid_transport_this_tick',0.),
        prior_signal_received=previous.get('signal_received',0.),
        prior_signal_receptor_work=previous.get('signal_receptor_work',0.),
        prior_signal_transport_work=previous.get('signal_transport_work',0.))

def fresh(vals):
    return dict(mean=vals.copy(),variance={k:FLOOR**2 for k in vals},
                window=None,details=[],gists=[],traces=0,archived_gists=0,blocked=0,paid=0.,retrieval_paid=0.,last=vals.copy())

class EpisodicTransportHistory(OutcomeHistory):
    def __init__(self,f,communication=None):
        super().__init__(f,communication)
        self.episodes={c.id:fresh(physical(f,c,self.cells[c.id]['measurements'])) for c in f.cells}
        self._pre={}
        self._paid_reads={}
        self.use_memory=True

    def capture_receipt_cue(self,f,communication,cid):
        cue=super().capture_receipt_cue(f,communication,cid)
        c=f.cells[cid]
        self._pre[cid]=dict(cue=cue,energy=c.energy)

    def episode_prediction(self,f,communication,cid):
        e=self.episodes.get(cid)
        if not e or not self.use_memory:return 0.
        key=context(signed_charge(f,f.cells[cid]),communication.local_cue(cid))
        rows=[r for w in e['details']+e['gists'] for r in w['outcomes'] if tuple(r['context'])==key]
        weights=[max(0.,1.-(f.tick-r['tick'])/RECENCY)*r['count'] for r in rows]
        w=fsum(weights)
        return fsum(q*r['mean'] for q,r in zip(weights,rows))/(2.+w)

    def gap_receptor_gain(self,f,communication,cid):
        base=super().gap_receptor_gain(f,communication,cid)
        score=self.episode_prediction(f,communication,cid)
        c=f.cells[cid]
        # Recall gated on physical eligible cue, full native receptor, living
        # energy; native communication still validates all exact constraints.
        if not score or not communication.local_cue(cid) or not c.alive or c.energy<=READ_FEE:return base
        from charge import RECEPTOR,CHANNEL
        if not c.inside.get(RECEPTOR,0.) or not c.inside.get(CHANNEL,0.) or communication._availability(c)<=0.:return base
        e=self.episodes[cid]
        paid=f.spend(cid,READ_FEE,'local episodic retrieval')
        assert paid==READ_FEE
        e['retrieval_paid']+=paid
        self._paid_reads[cid]=paid
        f._sync(c)
        return base+(1.-base)*score if score>=0 else base+(base-.25)*score

    def _outcome(self,f,cid,communication):
        r=communication.last_received.get(cid) if communication else None
        pre=self._pre.get(cid)
        if not r or not pre or r['tick']!=f.tick or r['amount']<1e-5:return None
        q0=r['before']['inside_charge_density']*r['before']['inside_volume']
        q1=r['after']['inside_charge_density']*r['after']['inside_volume']
        cost=r['paid']+r['receptor_paid']+self._paid_reads.get(cid,0.)
        benefit=(abs(q0)-abs(q1))/(r['amount']*f.charge.densities[POS])-cost/max(pre['energy'],cost)
        return dict(tick=f.tick,context=list(context(q0,pre['cue'])),
                    mean=max(-1.,min(1.,benefit)),count=1,
                    q_before=q0,q_after=q1,receipt=r['amount'],paid=cost)

    @staticmethod
    def _gist(w):
        out={}
        for r in w['outcomes']:
            key=tuple(r['context']);p=out.setdefault(key,dict(tick=r['tick'],context=list(key),mean=0.,count=0))
            p['tick']=max(p['tick'],r['tick'])
            p['mean']=(p['mean']*p['count']+r['mean']*r['count'])/(p['count']+r['count'])
            p['count']+=r['count']
        return {k:deepcopy(w[k]) for k in ('start','end','peak','paid')}|dict(outcomes=list(out.values()))

    def _close(self,f,cid,e):
        w=e['window'];e['window']=None
        tier='detail' if w['peak']>=DETAIL else 'gist' if w['peak']>=GIST else 'trace'
        c=f.cells[cid];fee=FEES[tier]
        if not c.alive or c.energy<fee:
            e['blocked']+=1;return
        paid=f.spend(cid,fee,'local episodic '+tier)
        assert paid==fee
        f._sync(c);e['paid']+=paid
        w['paid']=paid
        if tier=='trace':
            e['traces']+=1;return
        if tier=='detail':
            e['details'].append(w)
            if len(e['details'])>CAP_DETAIL:e['gists'].append(self._gist(e['details'].pop(0)))
        else:e['gists'].append(self._gist(w))
        if len(e['gists'])>CAP_GIST:
            e['gists'].pop(0);e['archived_gists']+=1

    def observe(self,f,communication=None,return_snapshot=True):
        # EndogenousHistory resolves exact pre-receipt gap cue. Physical
        # baseline sees no invented event label; all values from this body.
        if communication is None or getattr(communication,'local_nutrient_tick',None)!=f.tick:
            raise ValueError("actual completed nutrient phase required before memory observation")
        rows={}
        for r in communication.local_nutrient_records:
            if r["tick"]!=f.tick:raise ValueError("stale nutrient event")
            rows.setdefault(r["cell"],[]).append(r)
        super().observe(f,communication,return_snapshot=False)
        for c in f.cells:
            prev=self.episodes.get(c.id,{}).get("last")
            vals=physical(f,c,self.cells[c.id]['measurements'],rows.get(c.id,()),prev)
            if c.id not in self.episodes:
                self.episodes[c.id]=fresh(vals);continue
            e=self.episodes[c.id]
            e['last']=vals.copy()
            if not c.alive:continue
            deviations={k:(v-e['mean'][k])/max(FLOOR,sqrt(e['variance'][k])) for k,v in vals.items()}
            rms=sqrt(fsum(q*q for q in deviations.values())/len(deviations))
            reaction=1.-exp(-rms/3.)
            for k,v in vals.items():
                delta=v-e['mean'][k];e['mean'][k]+=RATE*delta
                e['variance'][k]=max(FLOOR**2,(1.-RATE)*(e['variance'][k]+RATE*delta*delta))
            if e['window'] is None:e['window']=dict(start=f.tick,end=f.tick,peak=0.,samples=[],outcomes=[])
            w=e['window'];w['end']=f.tick;w['peak']=max(w['peak'],reaction)
            w['samples'].append(dict(tick=f.tick,values=vals,deviations=deviations,reaction=reaction))
            outcome=self._outcome(f,c.id,communication)
            if outcome:w['outcomes'].append(outcome)
            if f.tick-w['start']+1>=WINDOW:self._close(f,c.id,e)
        self._pre={}
        self._paid_reads={}
        return self.snapshot() if return_snapshot else None

    def snapshot(self):
        d=super().snapshot()
        d['episodic']={'schema':2,'use_memory':self.use_memory,
                       'cells':{str(i):deepcopy(e) for i,e in self.episodes.items()}}
        return d

    @classmethod
    def from_dict(cls,d):
        o=super().from_dict(d);ext=d['episodic']
        if ext['schema']!=2:raise ValueError('episodic history schema')
        o.episodes={int(i):deepcopy(e) for i,e in ext['cells'].items()}
        o.use_memory=ext['use_memory'];o._pre={};o._paid_reads={}
        return o
```
