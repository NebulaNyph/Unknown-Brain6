# Paid local M5 signal and movement decisions

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_m5_integrated/autonomous_signals.py`

SHA-256: `112e809b80ed636321d01d05e35d1e20def9ce1e6a2c5b605e18f22dde925c35`

```python
"""Native M3 physiological feedback. No semantic command or neuron role.

A positive intracellular signed-species imbalance is relieved by paid
material export to the local exposed gap, from the cell's actual inventory.
This is one explicit generic constitutive homeostatic law, not a learned
or spontaneous brain. Exact M3 LocalCommunication handles all transfer,
receptors and geometry; NativeHistory can attenuate funded receipt.
"""
from math import fsum
from charge import POS,NEG
from cached_communication import CachedCommunication as LocalCommunication
from communication import MAX_RELEASE
from endogenous_history import EndogenousHistory

EXCESS_MIN=.0008 # absolute signed model charge; gate on physical amount
FRACTION_MIN=.01 # relative intracellular signed concentration imbalance
RELAX_FRACTION=.5 # at most half of measured positive excess per tick

class AutonomousSignals:
    def __init__(self,f,history=True):
        self.f=f
        self.communication=LocalCommunication(f)
        self.history=EndogenousHistory(f,self.communication) if history else None
        self.last_tick=f.tick
        self.records=[]
        self.last_decisions={}

    def deviation(self,c):
        d=self.f.charge.densities
        q=fsum(c.inside.get(k,0.)*v for k,v in d.items())
        denominator=fsum(c.inside.get(k,0.)*abs(v) for k,v in d.items())
        relative=q/denominator if denominator else 0.
        # Actual release permeability=.5 of request at full channel and
        # boundary availability; desired export half excess, never exceed
        # excess. Lesioned or weak path can only reduce realized release.
        request=min(MAX_RELEASE,2.*RELAX_FRACTION*q/d[POS]) if q>EXCESS_MIN and relative>FRACTION_MIN else 0.
        return dict(signed_charge=q,relative_imbalance=relative,request=request)

    def after_step(self):
        f=self.f;n=self.communication
        if f.tick!=self.last_tick+1:raise ValueError('one communication phase after each actual physical tick')
        if f.p.developmental_cycle!=f.tick:raise ValueError('world and population clock mismatch')
        self.last_tick=f.tick
        n.refresh_geometry()
        # Receive only earlier released material before current secretion.
        # Unrestricted actual cells are processed in stable lineage order.
        # Rotate order deterministically to limit permanent index advantage.
        cells=list(f.cells)
        offset=f.tick%len(cells)
        cells=cells[offset:]+cells[:offset]
        receives=[]
        for c in cells:
            if self.history and hasattr(self.history,'capture_receipt_cue'):
                self.history.capture_receipt_cue(f,n,c.id)
            gain=self.history.gap_receptor_gain(f,n,c.id) if self.history else 1.
            row=n.receive(c.id,gain=gain)
            if row:
                receives.append(row);self.records.append(row)
        releases=[]
        for c in cells:
            state=self.deviation(c)
            self.last_decisions[c.id]=state
            if state['request']>0. and c.alive:
                row=n.release(c.id,state['request'])
                if row:
                    row.update(state)
                    releases.append(row);self.records.append(row)
        if self.history:self.history.observe(f,n,return_snapshot=False)
        f.audit()
        return dict(tick=f.tick,releases=releases,receives=receives)

    def step(self):
        self.f.step()
        return self.after_step()

def run(capacity=8,ticks=20,history=True):
    from integrated import IntegratedFoundation,initial_fixture
    f=IntegratedFoundation(**initial_fixture(capacity))
    # Native M2 actual growth; no manually instantiated neural cells.
    # Attach physiology at founder, not at filled capacity.
    a=AutonomousSignals(f,history=history)
    while len(f.cells)<capacity and f.tick<200:a.step()
    birth=f.tick
    for _ in range(ticks):a.step()
    return f,a,birth

if __name__=='__main__':
    import json,sys
    f,a,birth=run(int(sys.argv[1]) if len(sys.argv)>1 else 8)
    print(json.dumps(dict(tick=f.tick,birth_tick=birth,cells=len(f.cells),releases=sum(r['kind']=='release' for r in a.records),receives=sum(r['kind']=='receive' for r in a.records),audit=f.audit()),sort_keys=True))
```

## `brain6_native_m5_integrated/motion_outcomes.py`

SHA-256: `baf4fa5694e0be3019068953ffb6b10e9419456b2adc6371fd13248443186473`

```python
"""M5 local fuel-motion outcome plasticity, no global drive or labels.

Actual previous paid movement is compared with its own cell's immediately
previous and following local fuel uptake. Extra fuel stored-energy minus
paid movement and trace work is a *local observed return*, not a proven
counterfactual (other native physical work occurs). Only a paired test can
establish whether acting on this imperfect expectation improves energy.
The existing native source motion proposal and constraints are unchanged.
"""
from math import fsum
from copy import deepcopy
from foundation import FUEL_ENERGY
from native_motion import local_fuel_cue
from group_motion import NativeGroupMotility

TRACE_COST = .000005
MAX_TRACES=24
RECENCY=40.
MIN_GAIN=.25

def local_context(f,c,rows):
    # Only actual reachable nonempty fuel reservoirs. No target outside reach.
    return [sorted([list(r[0]) for r in rows]),c.energy<.1]

def current_uptake(f):
    out={}
    for row in reversed(f.uptake_records):
        t,i,s,q=row[:4]
        if t<f.tick:break
        if t==f.tick and s=='fuel':out[i]=out.get(i,0.)+q
    return out

class OutcomeMotion(NativeGroupMotility):
    def __init__(self,f):
        super().__init__(f)
        self.pending={}
        self.traces={}
        self.enabled=True
        self.learn=True
        self.last_predictions={}

    def _complete(self,uptake):
        f=self.f
        for i,prev in self.pending.items():
            c=f.cells[i]
            if prev['tick']+1!=f.tick or not c.alive or not self.learn or c.energy<TRACE_COST:continue
            after=uptake.get(i,0.)
            marginal=(after-prev['fuel_uptake'])*FUEL_ENERGY
            net=marginal-prev['motion_work']-TRACE_COST
            # Scale by real paid movement, preventing tiny outcomes from
            # exceeding unit magnitude. No fictitious positive reward.
            normalized=max(-1.,min(1.,net/max(prev['motion_work']+TRACE_COST,TRACE_COST)))
            paid=f.spend(i,TRACE_COST,'local movement outcome trace')
            assert paid==TRACE_COST
            f._sync(c)
            r={**prev,'next_tick':f.tick,'next_fuel_uptake':after,
               'next_energy':c.energy,'next_internal_fuel':c.inside.get('fuel',0.),
               'next_damage':f.maintenance[i].damage if i in f.maintenance else None,
               'marginal_fuel_energy':marginal,'observed_net':net,
               'normalized':normalized,'trace_paid':paid}
            seq=self.traces.setdefault(i,[]);seq.append(r);del seq[:-MAX_TRACES]
        self.pending={}

    def prediction(self,cid,context):
        records=[r for r in self.traces.get(cid,[]) if r['context']==context]
        weights=[max(0.,1.-(self.f.tick-r['next_tick'])/RECENCY) for r in records]
        w=fsum(weights)
        return fsum(v*r['normalized'] for v,r in zip(weights,records))/(2.+w)

    def step(self,local_gain=None,protected_points=()):
        f=self.f
        uptake=current_uptake(f)
        self._complete(uptake)
        pre={};gains={}
        for c in f.cells:
            if not c.alive:continue
            _,rows=local_fuel_cue(f,c)
            key=local_context(f,c,rows)
            base=(local_gain or {}).get(c.id,1.)
            score=self.prediction(c.id,key) if self.enabled else 0.
            self.last_predictions[c.id]=score
            gains[c.id]=max(MIN_GAIN,min(1.1,base+(base-MIN_GAIN)*min(0.,score)+(1.1-base)*max(0.,score)))
            pre[c.id]=dict(tick=f.tick,context=key,position=list(c.position),
                   fuel_uptake=uptake.get(c.id,0.),energy=c.energy,
                   internal_fuel=c.inside.get('fuel',0.),
                   damage=f.maintenance[c.id].damage if c.id in f.maintenance else None,
                   gain=gains[c.id])
        row=super().step(local_gain=gains,protected_points=protected_points)
        for r in row['paid']:
            i=r['cell']
            self.pending[i]={**pre[i],'motion_work':r['paid'],'distance':r['distance']}
        return row
```

## `brain6_native_m5_integrated/fuel_adaptation.py`

SHA-256: `cda8db09078b84bc20e863dc34bffdf111f1dd494021e20be945e798329f867d`

```python
"""Local reserve-aware motility, no predefined target/goal or free resources."""
from math import fsum, dist
from group_motion import NativeGroupMotility
from native_motion import local_fuel_cue
from foundation import LOCAL_REACH,FUEL_ENERGY,MAINTENANCE
from copy import deepcopy
from m4_integrated import NativeM4Embodied
from acquisition_trial import prepare
import json, argparse

# Explicit finite biochemical rest gates, not trained cognition.
# Reserve threshold is usable energy plus stored chemical energy needed for
# 20 full maintenance-only ticks; movement never draws beneath this amount.
RESERVE_TICKS=20
# Local stock sufficiency expresses 30 maximum oxidation quanta (.1 per
# tick) per nearby actual competitor. Does not promise a cell owns them.
OXIDATION_QUANTUM=.1
ANTICIPATION_TICKS=30

class ReserveMotility(NativeGroupMotility):
    def __init__(self,f):
        super().__init__(f)
        self.adaptation=[]
        self.reserve_enabled=True
    def gate(self,c):
        f=self.f
        cue,rows=local_fuel_cue(f,c)
        # Only actual current local reservoir positions and local proximity.
        # A cell has no knowledge outside its sensory radius. Nearby competing
        # bodies are measured physically, not assigned a global cell count.
        stocks=[]
        neighbors=[n for n in f.cells if n.alive and dist(n.position,c.position)<=LOCAL_REACH]
        for p,q,_,_ in rows:
            count=sum(dist(n.position,p)<=LOCAL_REACH for n in neighbors)
            stocks.append(q/max(1,count))
        accessible=fsum(stocks)
        stored=c.inside.get('fuel',0.)
        chemical=FUEL_ENERGY*stored
        reserve=c.energy+chemical
        # Budget for an unchanged per-distance work law. Preserve at least
        # 20 maintenance-only ticks of immediately usable energy.
        reserve_ok=c.energy>RESERVE_TICKS*MAINTENANCE+.02
        # When stock is locally abundant, conserve movement work while
        # physical uptake continues. Running short prompts movement while
        # some cue is still visible. Absent cue or low budget => rest.
        abundant=accessible+stored>=ANTICIPATION_TICKS*OXIDATION_QUANTUM
        move=bool(rows) and reserve_ok and not abundant
        return dict(cell=c.id,move=move,visible_fuel=fsum(r[1] for r in rows),
                    per_local_competitor=accessible,stored_fuel=stored,
                    reserve=reserve,usable_energy=c.energy,abundant=abundant,
                    reserve_ok=reserve_ok,local_competitors=len(neighbors))
    def step(self,local_gain=None,protected_points=()):
        rows={c.id:self.gate(c) for c in self.f.cells if c.alive}
        # gate is per-cell; no global turn-on or goal. Nonmoving cells remain
        # fixed; original cohesion and collision checks still enforce geometry.
        self.eligible_override={i for i,r in rows.items() if r['move'] or not self.reserve_enabled}
        result=super().step(local_gain=local_gain,protected_points=protected_points)
        self.adaptation.append(dict(tick=self.f.tick,gates=list(rows.values()),
                                    accepted=result['movers']))
        return result

def run(ticks=150):
    from acquisition_trial import trial
    o,near,far=prepare()
    result=[]
    for mode in ('adaptive','continuous','stationary'):
        b=deepcopy(o)
        if mode=='adaptive':b.motion=ReserveMotility(b.f)
        s=trial(b,far,mode!='stationary',ticks)
        s['mode']=mode
        if mode=='adaptive':
            s['adaptive_gate_summary']=[dict(tick=r['tick'],proposed=sum(g['move'] for g in r['gates']),
              abundant=sum(g['abundant'] for g in r['gates']),reserve_ok=sum(g['reserve_ok'] for g in r['gates']),
              accepted=r['accepted']) for r in b.motion.adaptation]
        print(json.dumps(s),flush=True)
        result.append(s)
    return result
if __name__=='__main__':
    p=argparse.ArgumentParser();p.add_argument('--ticks',type=int,default=150)
    run(p.parse_args().ticks)
```
