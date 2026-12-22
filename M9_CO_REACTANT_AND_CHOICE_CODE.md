# M9 symbolic co-reactant and M8 local choice robustness

Complete selected actual files, with relative archive path and exact SHA-256.

## brain6_native_m9_respiration/respiration.py

SHA-256: 06aa6d30ef7f52f5b9612cb45d727ed6419382b3ad94aa6790d88ba2602ae5c9

````python

"""Native M9 finite symbolic co-reactant-dependent fuel oxidation.

Explicit experimental source extension. Original fuel oxidation has no
literal oxygen/electrons. This model uses a neutral generic oxidant parcel
and exact original funded stoichiometric reaction, retaining spent material.
No redox chemistry, oxygen, mitochondria, biological respiratory claims.
"""
from copy import deepcopy
from math import fsum,isfinite
from digital_science.substrate.atoms import DigitalAtom
from digital_science.selective_boundaries import SelectiveBoundary
from expression import has_inherited_template
from charge import clip
from foundation import FUEL_ENERGY
from digestion import DigestionFoundation,atomic_food_fixture,atomic_audit,LocalDigestion

OXIDANT='symbolic_oxidant'
SPENT='symbolic_spent_oxidant'
CHANNEL='oxidant_transport_polymer'
CHANNEL_MASS=.04
CHANNEL_WORK=.015
OX_PER_REACTION=.05
OX_UPTAKE_REQUEST=.08
OX_RESERVE=.10
OX_COST=.04

def oxidant_fixture(per_reservoir=4.):
    if not isfinite(per_reservoir) or per_reservoir<0:raise ValueError('finite declared initial oxidant stock')
    opts,seed=atomic_food_fixture()
    opts['reservoirs']=deepcopy(opts['reservoirs'])
    seed=deepcopy(seed)
    # Additional explicitly declared neutral, zero free-energy source atom
    # parcels at existing exact spatial samples. Atomic snapshots are
    # provenance only, projected material is a single actual field stock.
    atoms=[DigitalAtom('oxidant_'+str(i),'X',pos,charge=0.,energy=0.,mass=per_reservoir)
           for i,pos in enumerate(sorted(opts['reservoirs'])) if per_reservoir>0.]
    for a in atoms:
        assert a.kind=='X' and a.energy==0. and a.charge==0.
        opts['reservoirs'][tuple(a.position)][OXIDANT]=a.mass
    mass=fsum(a.mass for a in atoms)
    seed['respiration_oxidant_atoms']=[a.snapshot() for a in atoms]
    seed['original_atomic_audit']=seed['audit'].copy()
    seed['audit']['input_mass']+=mass
    seed['audit']['projected_mass']+=mass
    assert seed['audit']['input_energy']==seed['original_atomic_audit']['input_energy']
    assert seed['audit']['input_charge']==seed['original_atomic_audit']['input_charge']
    seed['initial_oxidant_mass']=mass
    return opts,seed

class RespiringFoundation(DigestionFoundation):
    def __init__(self,*a,**kw):
        self.initial_oxidant=fsum(r.get(OXIDANT,0.)+r.get(SPENT,0.) for r in kw.get('reservoirs',{}).values())+fsum(kw.get('founder',{}).get(k,0.) for k in (OXIDANT,SPENT))
        assert kw.get('founder',{}).get(SPENT,0.)==0.
        self.oxidant_assembly_enabled=True
        self.oxidant_records=[]
        self.oxidant_assemblies=[]
        self.oxidation_attempts=[]
        super().__init__(*a,**kw)
    def _assemble_oxidant_channel(self,c):
        if not self.oxidant_assembly_enabled or not c.alive or c.boundary<1. or not has_inherited_template(c) or not self.transport_ready(c):return False
        reg=self.expression_regulators.get(c.id)
        if reg is None or reg.state.active_capabilities().get('material_transport',0.)<=0:return False
        q=max(0.,CHANNEL_MASS-c.inside.get(CHANNEL,0.))
        if q<=1e-12:return False
        work=CHANNEL_WORK*q/CHANNEL_MASS
        if self._reaction(c,'native_oxidant_channel_assembly',{'precursor':q},{CHANNEL:q},work=work):
            self._sync(c);self.oxidant_assemblies.append(dict(tick=self.tick,cell=c.id,amount=q,paid=work))
            return True
        return False
    def _oxidant_uptake(self,c):
        # Existing actual local source reach, no global supply. Paid second
        # selective aperture must be physically assembled and alive.
        p=.8*clip(c.inside.get(CHANNEL,0.)/CHANNEL_MASS)*clip(c.boundary) if c.alive and self.transport_ready(c) else 0.
        if p<=0. or c.energy<=0. or not self.compartments.contains(str(c.id),c.position):return 0.
        remaining=min(OX_UPTAKE_REQUEST,max(0.,OX_RESERVE-c.inside.get(OXIDANT,0.))/p)
        moved_total=0.
        for _,pos in self._nearby(c):
            available=self.world.resources.available(OXIDANT,pos,radius=.0001)
            request=min(remaining,available/p,c.energy/(OX_COST*p))
            if request<=1e-15:continue
            boundary=SelectiveBoundary(str(c.id),{OXIDANT:p})
            ev=boundary.transfer(OXIDANT,pos,c.position,request)
            paid=self.spend(c.id,ev.transferred*OX_COST,'native paid oxidant uptake')
            assert abs(paid-ev.transferred*OX_COST)<1e-12
            staged=self.world.resources.consume(OXIDANT,pos,ev.transferred,radius=.0001,source_id=str(c.id),timestamp=self.tick)
            assert abs(staged-ev.transferred)<1e-12
            assert abs(c.chemical.outside.get(OXIDANT,0.))<1e-12
            c.chemical.add_outside(OXIDANT,staged);c.chemical.set_permeability(OXIDANT,p)
            moved=c.chemical.transport_in(OXIDANT,request)
            residual=c.chemical.outside.pop(OXIDANT,0.)
            if residual:self.world.resources.deposit(OXIDANT,pos,residual,source_id=str(c.id),timestamp=self.tick,
                                                      reason='return selectively blocked oxidant')
            assert abs(moved-ev.transferred)<1e-12
            self.oxidant_records.append(dict(tick=self.tick,cell=c.id,position=pos,amount=moved,paid=paid,permeability=p))
            moved_total+=moved;remaining-=request
            self._sync(c)
            if remaining<=1e-15:break
        return moved_total
    def _before_uptake(self,c):
        # Uses existing body phase; no extra physical clock.
        super()._before_uptake(c)
        self._assemble_oxidant_channel(c)
        self._oxidant_uptake(c)
    def _reaction(self,c,rid,reactants,products,work=0.,release=0.):
        if rid!='fuel_oxidation':
            return super()._reaction(c,rid,reactants,products,work,release)
        # Only intercepted exact existing native recipe on this new branch.
        # Actual retained co-reactant may be used after channel lesion;
        # transport is not a made-up direct oxidation switch.
        assert reactants=={'fuel':.1} and products=={'waste':.1} and release==.2 and work==0.
        available=c.inside.get(OXIDANT,0.);fuel=c.inside.get('fuel',0.)
        if not c.alive or available<OX_PER_REACTION-1e-12:
            self.oxidation_attempts.append(dict(tick=self.tick,cell=c.id,occurred=False,reason='oxidant absent',fuel=fuel,oxidant=available))
            return False
        # No tolerance-based free matter. Source original wrapper rejects
        # partial reaction progress; it also retains exact real mass/work.
        done=super()._reaction(c,'fuel_oxidation',{'fuel':.1,OXIDANT:OX_PER_REACTION},
                               {'waste':.1,SPENT:OX_PER_REACTION},work=0.,release=FUEL_ENERGY*.1)
        self.oxidation_attempts.append(dict(tick=self.tick,cell=c.id,occurred=done,
            reason='stoichiometric reaction' if done else 'insufficient full feasible reactants',
            fuel=fuel,oxidant=available))
        return done
    def oxidant_audit(self):
        def total(k):
            return self.world.resources.total(k)+fsum(c.inside.get(k,0.)+c.chemical.outside.get(k,0.) for c in self.cells)
        unspent=total(OXIDANT);spent=total(SPENT)
        error=unspent+spent-self.initial_oxidant
        successful=sum(r[2]=='fuel_oxidation' for r in self.reaction_records)
        spent_error=spent-successful*OX_PER_REACTION
        assert abs(error)<1e-9 and abs(spent_error)<1e-9
        return dict(oxidant_initial=self.initial_oxidant,oxidant_remaining=unspent,spent_oxidant=spent,
                    oxidant_error=error,spent_stoichiometric_error=spent_error,reactions=successful)
    def audit(self):
        a=super().audit()
        a.update(self.oxidant_audit())
        return a

````

## brain6_native_m8_integrated_guarded/interoceptive_choice.py

SHA-256: ad8df92ddeeeda5ceabbbb820dde3a6fa47bddb8e2bff26554d017cae71446f0

````python

"""M8 experimental discrete local reserve choice on actual M7 body.

Use previously paid M5 movement-outcome traces and retained physical M6
episodes. An otherwise feasible native movement may be declined for a tick
if the own body's recent actual movement return was adverse, currently
funded local fuel permits a normal oxidation, and previously measured
physical workload/charge/waste needs already consume real work. No semantic
action command, emotion, global utility or goal. Native reserve, geometry and
energy rules still gate all accepted movement. Rest does not suppress other
chemical work. This is a small explicit local policy, not free will.
"""
from math import fsum
from copy import deepcopy
from m7_integrated import NativeM7
from m5_integrated import IntegratedMotion
from motion_outcomes import local_context
from native_motion import local_fuel_cue
from fuel_adaptation import OXIDATION_QUANTUM
from waste_clearance import WASTE

RECALL_FEE=.000003
RETURN_THRESHOLD=-.25
MEMORY_TICKS=40
MAX_DIAGNOSTIC_CHOICES=256

class ChoiceMotion(IntegratedMotion):
    def __init__(self,f):
        super().__init__(f)
        self.choice_enabled=True
        self.previous={}
        self.episode_history=None
        self.choices=[]
    def prepare_previous(self,body):
        # This is a read of actual completed tick, not a new independent
        # stored experience or synthetic physiological state.
        f=body.f;h=body.signals.history
        self.episode_history=h
        rows=body.clearance.last_records if body.clearance is not None else []
        by={}
        for r in rows:
            if r['tick']==f.tick:by[r['cell']]=by.get(r['cell'],0.)+r['paid']
        self.previous={c.id:dict(tick=f.tick,energy=c.energy,fuel=c.inside.get('fuel',0.),
                    waste=c.inside.get(WASTE,0.),waste_work=by.get(c.id,0.),
                    observed=deepcopy(h.episodes[c.id]['last']) if c.id in h.episodes else {})
                       for c in f.cells if c.alive}

    def gate(self,c):
        row=super().gate(c)
        f=self.f;old=self.previous.get(c.id)
        if not old or old['tick']!=f.tick-1 or not row['move'] or not self.reserve_enabled:
            return row
        h=self.episode_history
        e=h.episodes.get(c.id,{}) if h else {}
        _,sources=local_fuel_cue(f,c)
        key=local_context(f,c,sources)
        expected=self.prediction(c.id,key)
        # Retained actual physical episodes qualify the context: at least
        # one paid detail sample showed fuel for ordinary oxidation within
        # the recent local history. No arbitrary history written by caller.
        qualifying=[w for w in e.get('details',[]) if w['paid']>0.
                    and old['tick']-w['end']<=MEMORY_TICKS and
                    any(s['values']['internal_fuel']>=OXIDATION_QUANTUM for s in w['samples'])]
        observed=old['observed']
        physical_work=old['waste_work']+fsum(observed.get(k,0.) for k in
                      ('nutrient_work','signal_receptor_work','signal_transport_work','digestion_work'))
        fuel=c.inside.get('fuel',0.)
        # Current own reserve is sufficient for one native oxidation, and
        # actual previous work was needed for at least one other physical
        # process: don't repeat a measured adverse motion unnecessarily.
        reconsider=bool(qualifying) and expected<RETURN_THRESHOLD and fuel>=OXIDATION_QUANTUM and physical_work>0.
        paid=0.
        if reconsider and self.choice_enabled and c.energy>RECALL_FEE:
            paid=f.spend(c.id,RECALL_FEE,'local interoceptive movement recall')
            assert paid==RECALL_FEE
            f._sync(c)
            row['move']=False
        self.choices.append(dict(tick=f.tick,cell=c.id,expected_local_motion_return=expected,
                                 prior=old,current_fuel=fuel,current_energy=c.energy,
                                 qualifying_paid_episodes=len(qualifying),prior_other_work=physical_work,
                                 feasible_before=True,rest_selected=bool(paid),recall_paid=paid))
        del self.choices[:-MAX_DIAGNOSTIC_CHOICES]
        return row

class NativeM8(NativeM7):
    def attach_choice(self):
        if not isinstance(self.motion,ChoiceMotion):
            # Preserve existing actual M5 motion history and pending work
            # rather than replacing stored outcome history with empty state.
            old=self.motion
            m=ChoiceMotion(self.f)
            m.__dict__.update(old.__dict__)
            self.motion=m
    def step(self,motion=False,signal=True):
        if motion and isinstance(self.motion,ChoiceMotion):
            self.motion.prepare_previous(self)
        return super().step(motion=motion,signal=signal)

````

## brain6_native_m8_habitat/habitat_choice.py

SHA-256: 2bca54e28f8f7883a70a9f057d2b06d11d74e24cd06b76c08097463555c2f6ca

````python

"""Matched durable state-dependent choice on two finite physical habitats.

Imports exact frozen M8; changes only the initial *location* of remaining
complex stock in one experimental arm. No new matter/energy, no timed
resource grants, no caller-controlled action or semantic stimulus. All
subsequent decisions use pre-existing physical native gates and paid memory.
"""
from copy import deepcopy
from math import fsum,dist
from collections import Counter
import json
from m8_integrated import NativeM8Integrated
from digestion import FOOD,atomic_audit
from foundation import LOCAL_REACH,FUEL_ENERGY

def setup():
    g=NativeM8Integrated()
    born=g.grow(limit=180)
    for _ in range(5):g.step()
    g.attach_clearance();g.step()
    g.attach_choice();g.motion.choice_enabled=False
    g.step(motion=True)
    assert g.f.tick==86
    return g,born

def relocate_complex(g):
    f=g.f;world=f.world.resources
    # Exact existing grid voxel center, outside every membrane, some but not
    # all native bodies can sense/reach it. No catalyst or fuel is relocated.
    target=tuple((int(x/world.cell_size)+.5)*world.cell_size for x in (.5375,.5025,.5025))
    original=set(f.reservoirs)
    assert target not in original and f.compartments.compartment_at(target) is None
    reachable=[c.id for c in f.cells if dist(c.position,target)<=LOCAL_REACH]
    assert 0<len(reachable)<len(f.cells)
    before=f.audit();d0=g.digestion.audit()
    moved=0.
    for p in original:
        available=world.available(FOOD,p,.0001)
        if available:
            moved+=world.consume(FOOD,p,available,radius=.0001,source_id='finite habitat placement',timestamp=f.tick)
    assert abs(moved-d0['remaining'])<1e-9
    world.deposit(FOOD,target,moved,source_id='finite habitat placement',timestamp=f.tick,
                  reason='conserved initial relocation of existing complex stock')
    f.reservoirs.append(target);f.reservoirs.sort();f._rebuild_compartments()
    g.signals.communication.refresh_geometry()
    after=f.audit()
    for key in ('matter','usable_energy','stored_fuel_energy','stored_complex_energy','spent'):
        assert abs(before[key]-after[key])<1e-9
    assert abs(g.digestion.audit()['remaining']-d0['remaining'])<1e-9
    return dict(target=target,initially_reachable=reachable,complex_relocated=moved)

def resident(f):return fsum(c.energy+FUEL_ENERGY*c.inside.get('fuel',0.) for c in f.cells if c.alive)

def run_branch(base,ticks=40,enabled=True):
    g=deepcopy(base);g.motion.choice_enabled=enabled
    f=g.f;start=f.tick;initial_energy=resident(f)
    u0=len(f.uptake_records);d0=len(g.digestion.reactions);n0=len(g.nutrients.records);w0=len(g.clearance.records)
    prior={};transitions=[];rows=[]
    for _ in range(ticks):
        motion,sig,_=g.step(motion=True)
        candidates={r['cell']:r for r in g.motion.choices if r['tick']==f.tick}
        selected={i:r for i,r in candidates.items() if r['rest_selected']}
        moved={r['cell'] for r in motion['paid']}
        gates={r['cell']:r for r in g.motion.adaptation[-1]['gates']}
        actions={c.id:('move' if c.id in moved else 'history_rest' if c.id in selected else 'native_rest')
                 for c in f.cells if c.alive}
        for i,act in actions.items():
            if i in prior and prior[i]['action']!=act:
                prev=prior[i]['action']
                if {prev,act}=={'move','history_rest'}:
                    transitions.append(dict(tick=f.tick,cell=i,before=prev,after=act,
                         gate=deepcopy(gates.get(i,{})),choice=deepcopy(candidates.get(i,{})),
                         prior=deepcopy(prior[i]),
                         fuel=f.cells[i].inside.get('fuel',0.),energy=f.cells[i].energy))
            prior[i]=dict(action=act,choice=deepcopy(candidates.get(i,{})),
                          fuel=f.cells[i].inside.get('fuel',0.),energy=f.cells[i].energy)
        h=g.signals.history
        rows.append(dict(tick=f.tick,alive=sum(c.alive for c in f.cells),functional=g.functional(),
              min_energy=min(c.energy for c in f.cells),resident_energy=resident(f),
              fuel_uptake=fsum(r[3] for r in reversed(f.uptake_records) if r[0]==f.tick and r[2]=='fuel'),
              complex_remaining=g.digestion.audit()['remaining'],
              digest_rows=len([r for r in g.signals.communication.local_digestion_records if r['kind']=='reaction']),
              digestion_work=fsum(r['paid'] for r in g.signals.communication.local_digestion_records),
              nutrient_work=fsum(r['paid'] for r in g.nutrients.last_records),
              waste_work=fsum(r['paid'] for r in g.clearance.last_records),
              waste_export=fsum(r['amount'] for r in g.clearance.last_records),
              repair_cells=sum(bool(r['repair']) for r in f.integrated_records if r['tick']==f.tick),
              receipt_count=len(sig['receives']),movers=len(moved),history_rest=len(selected),
              movement_work=motion['paid_total'],movement_reason=motion['reason'],connected=motion['connected_after'],
              retention_paid=fsum(e['paid'] for e in h.episodes.values()),
              recall_paid=fsum(e['retrieval_paid'] for e in h.episodes.values()),
              discrete_recall=f.spent_by_reason.get('local interoceptive movement recall',0.),
              audit=atomic_audit(f,g.seed),waste_error=g.clearance.audit()['waste_error']))
    summary=dict(start=start,end=f.tick,enabled=enabled,initial_resident_energy=initial_energy,
        resident_energy=resident(f),alive=sum(c.alive for c in f.cells),functional=g.functional(),
        unmet=sum(c.unmet_maintenance for c in f.cells),
        max_matter_error=max(abs(r['audit']['matter_error']) for r in rows),
        max_energy_error=max(abs(r['audit']['energy_error']) for r in rows),
        max_charge_error=max(abs(r['audit']['charge_error']) for r in rows),
        max_waste_error=max(abs(r['waste_error']) for r in rows),
        total_fuel_uptake=fsum(r[3] for r in f.uptake_records[u0:] if r[2]=='fuel'),
        complex_consumed=fsum(r['consumed'] for r in g.digestion.reactions[d0:]),
        complex_remaining=g.digestion.audit()['remaining'],
        nutrient_work=fsum(r['paid'] for r in g.nutrients.records[n0:]),
        nutrient_import=fsum(r['amount'] for r in g.nutrients.records[n0:] if r['kind']=='import'),
        waste_export=fsum(r['amount'] for r in g.clearance.records[w0:]),
        motion_work=fsum(r['movement_work'] for r in rows),mover_ticks=sum(r['movers'] for r in rows),
        history_rest_ticks=sum(r['history_rest'] for r in rows),
        discrete_recall=g.f.spent_by_reason.get('local interoceptive movement recall',0.),
        transitions=transitions,transition_counts=dict(Counter(x['before']+'→'+x['after'] for x in transitions)),
        reasons=dict(Counter(r['movement_reason'] for r in rows)),rows=rows)
    return summary

def main():
    common,born=setup();print('common',born,common.f.tick,'remaining',common.digestion.audit()['remaining'],flush=True)
    for habitat in ('original','relocated'):
        base=deepcopy(common);placement=relocate_complex(base) if habitat=='relocated' else None
        print('habitat',habitat,placement,flush=True)
        for enabled in (True,False):
            r=run_branch(base,40,enabled)
            r['habitat']=habitat;r['placement']=placement
            name=f'{habitat}_{"active" if enabled else "masked"}.json'
            with open(name,'w') as fp:json.dump(r,fp,indent=2)
            print(json.dumps({k:v for k,v in r.items() if k not in ('rows','transitions')},sort_keys=True),flush=True)
if __name__=='__main__':main()

````
