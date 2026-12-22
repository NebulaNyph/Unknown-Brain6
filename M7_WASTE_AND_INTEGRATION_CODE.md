# M7 actual waste and integrated source; early M8 choice

Complete selected source files, unchanged. Original relative path and exact SHA-256 precede each block.

## brain6_native_m7_integrated/waste_clearance.py

SHA-256: 74d30d0a9889396c7102dce6d89473c762fc21891b37be14af2e8a0a07b0a971

````python

"""Native M7 conserved selective export of actual metabolic waste.

Original source fuel oxidation produces real 'waste' material but baseline
M2 never exports it. This explicit new general-cell mechanism synthesizes
a generic waste-selective polymer from existing precursor (original
template, transport capability, paid fully feasible reaction). Actual
waste moves down concentration difference into finite existing exposed
exterior ResourceField samples, paying per-unit transport work. No
deletion, fake toxicity, new waste identity or biological organ claims.
"""
from math import pi,fsum
from digital_science.selective_boundaries import SelectiveBoundary
from expression import has_inherited_template,POLYMER,TRANSPORT_MIN
from charge import clip
from foundation import SOURCE_RADIUS_CAP

WASTE='waste'
CLEARANCE='waste_selective_polymer'
CLEARANCE_MASS=.04
CLEARANCE_WORK=.015
EXPORT_COST=.04
MAX_REQUEST=.10
EXTERIOR_CAP=2.0  # finite generic model waste per real field voxel
# Single founder capacity experiment explicitly shares old two separate
# precursor/fuel 2-unit limits in one 4-unit soluble occupancy budget.
# Density normalized by actual source radius, not a biological value.
REFERENCE_VOLUME=4*pi*SOURCE_RADIUS_CAP**3/3.
MAX_SOLUBLE_DENSITY=4./REFERENCE_VOLUME

class WasteClearance:
    def __init__(self,f,exterior_cap=EXTERIOR_CAP):
        if not 0.<exterior_cap<=EXTERIOR_CAP:raise ValueError("finite local waste capacity")
        self.exterior_cap=float(exterior_cap)
        self.f=f;self.last_tick=f.tick
        self.records=[];self.assemblies=[];self.last_records=[]
        self.exterior_samples=set()
        self.enabled=True;self.assembly_enabled=True
        self.baseline_waste=self.total_waste()
        self.baseline_oxidation=self.oxidation_total()
    def oxidation_total(self):
        from foundation import FUEL_ENERGY
        return fsum(r[4]/FUEL_ENERGY for r in self.f.reaction_records if r[2]=='fuel_oxidation')
    def total_waste(self):
        f=self.f
        return f.world.resources.total(WASTE)+fsum(c.inside.get(WASTE,0.)+c.chemical.outside.get(WASTE,0.) for c in f.cells)
    def audit(self):
        expected=self.baseline_waste+self.oxidation_total()-self.baseline_oxidation
        error=self.total_waste()-expected
        assert abs(error)<1e-9,(self.total_waste(),expected,error)
        return dict(waste_total=self.total_waste(),waste_expected=expected,waste_error=error,
                    outside_waste=self.f.world.resources.total(WASTE),
                    inside_waste=fsum(c.inside.get(WASTE,0.) for c in self.f.cells))
    def _base_gate(self,c):
        f=self.f
        return (c.alive and c.boundary>=1. and f.transport_ready(c) and has_inherited_template(c)
                and f.compartments.contains(str(c.id),c.position))
    def assemble(self,c):
        f=self.f
        if not self.enabled or not self.assembly_enabled or not self._base_gate(c):return False
        missing=max(0.,CLEARANCE_MASS-c.inside.get(CLEARANCE,0.))
        if missing<=1e-12:return False
        # Original DevelopmentalRegulator actual available transport gene.
        regulator=f.expression_regulators.get(c.id)
        cap=regulator.state.active_capabilities().get('material_transport',0.) if regulator is not None else 0.
        if cap<=0. or c.energy<=0.:return False
        work=CLEARANCE_WORK*missing/CLEARANCE_MASS
        if not f._reaction(c,'native_waste_selective_assembly',{'precursor':missing},{CLEARANCE:missing},work=work):
            return False
        f._sync(c)
        self.assemblies.append(dict(tick=f.tick,cell=c.id,amount=missing,paid=work,capability=cap))
        return True
    def _amount(self,pos):
        return self.f.world.resources.available(WASTE,pos,radius=.0001)
    def export(self,c):
        f=self.f
        if not self.enabled or not self._base_gate(c):return None
        p=.75*clip(c.inside.get(CLEARANCE,0.)/CLEARANCE_MASS)*clip(c.boundary)
        before=c.inside.get(WASTE,0.)
        if p<=0. or before<=0. or c.energy<=0.:return None
        vi=4*pi*f.compartments.compartments[str(c.id)].radius**3/3.
        vo=f.world.resources.cell_size**3
        ci=before/vi
        # Select only currently reachable actual exterior reservoirs.
        # Nearest among those with capacity and positive chemical gradient.
        choices=[]
        for distance,pos in f._nearby(c):
            exterior=self._amount(pos);co=exterior/vo
            if exterior<self.exterior_cap-1e-12 and ci>co:
                choices.append((distance,pos,exterior,co))
        if not choices:return None
        _,pos,exterior,co=min(choices)
        desired=(ci-co)/(1./vi+1./vo)
        request=min(desired,MAX_REQUEST,before/p,(self.exterior_cap-exterior)/p,c.energy/(EXPORT_COST*p))
        if request<=1e-15:return None
        b=SelectiveBoundary(str(c.id),{WASTE:p})
        transfer=b.transfer(WASTE,c.position,pos,request)
        cost=transfer.transferred*EXPORT_COST
        paid=f.spend(c.id,cost,'native paid metabolic waste export')
        assert abs(paid-cost)<1e-12
        assert abs(c.chemical.outside.get(WASTE,0.))<1e-12
        c.chemical.set_permeability(WASTE,p)
        moved=c.chemical.transport_out(WASTE,request)
        released=c.chemical.outside.pop(WASTE,0.)
        assert abs(moved-transfer.transferred)<1e-12 and abs(released-moved)<1e-12
        f.world.resources.deposit(WASTE,pos,released,source_id=str(c.id),timestamp=f.tick,
                                  reason='conserved paid metabolic waste export')
        f._sync(c);f.audit();self.audit()
        after=self._amount(pos)
        assert after<=self.exterior_cap+1e-12
        row=dict(tick=f.tick,cell=c.id,position=pos,amount=moved,paid=paid,requested=request,
                 gradient=ci-co,inside_before=before,inside_after=c.inside.get(WASTE,0.),
                 outside_before=exterior,outside_after=after,permeability=p)
        self.records.append(row);self.last_records.append(row)
        self.exterior_samples.add(pos)
        return row
    def occupied_positions(self):
        # Metadata addresses only; actual current exterior inventory queried.
        # Also include existing reachable-source reservoir waste (e.g.
        # attached after a prior cleared state), never a separate material pool.
        return sorted(p for p in set(self.f.reservoirs)|self.exterior_samples if self._amount(p)>1e-15)
    def step(self):
        f=self.f
        if f.tick!=self.last_tick+1 or f.p.developmental_cycle!=f.tick:
            raise ValueError('one waste clearance phase per actual body tick')
        self.last_tick=f.tick;self.last_records=[]
        for c in f.cells:
            self.assemble(c)
            self.export(c)
        f.audit();self.audit()
        return self.last_records.copy()

from scale_spatial import SpatialFoundation
class CrowdedFounder(SpatialFoundation):
    """Separate one-cell causal experiment: finite soluble occupancy.
    No assumption of waste chemical toxicity. Actual precursor/fuel/waste
    all consume the explicitly bounded soluble volume; waste clearance
    permits more real nutrient uptake. Not enabled in the multi-cell proof.
    """
    def __init__(self,*a,**kw):
        if kw.get('capacity',1)!=1:raise ValueError('one founder crowding model only')
        super().__init__(*a,**kw)
        self.occupancy_records=[]
    def soluble_free(self,c):
        volume=4*pi*self.compartments.compartments[str(c.id)].radius**3/3.
        capacity=MAX_SOLUBLE_DENSITY*volume
        occupied=fsum(c.inside.get(k,0.) for k in ('precursor','fuel',WASTE))
        return max(0.,capacity-occupied)
    def _uptake(self,c,resource,request):
        before=request
        if resource in ('precursor','fuel'):
            # Foundation's original .8 permeability means at most .8 times
            # requested actual uptake; cap the real admitted amount at free
            # volume, no removal of overfull stock or creation of space.
            request=min(request,self.soluble_free(c)/.8)
        moved=super()._uptake(c,resource,request)
        self.occupancy_records.append(dict(tick=self.tick,cell=c.id,resource=resource,
            desired=before,allowed=request,transferred=moved))
        return moved

````

## brain6_native_m7_integrated/m7_integrated.py

SHA-256: b6bc5c6178096c820c5fa98bcf02571fa8c646088adf91b6f11b99361050b001

````python

"""M7 actual waste export integrated into M6's single physical clock."""
from copy import deepcopy
from math import fsum,dist
import json,sys
from m6_integrated import NativeM6,scarce_habitat
from waste_clearance import WasteClearance,CLEARANCE,CLEARANCE_MASS,EXTERIOR_CAP
from group_motion import connected,edges
from scaled_run import atomic_audit
from foundation import FUEL_ENERGY

class NativeM7(NativeM6):
    def __init__(self,target=16):
        super().__init__(target,transport_growth=True)
        # This bounded integration preserves M6's tested exact founding
        # trajectory. Clearance attaches to an already actual M6 body,
        # not an independently generated adult or fake organ.
        self.clearance=None
    def attach_clearance(self):
        if self.clearance is not None:raise ValueError('clearance already attached')
        self.clearance=WasteClearance(self.f)
    def before_signals(self):
        # M6 nutrient transport already runs after the one actual motion
        # solver. Add clearance after nutrient transfers and before signal/
        # episodic observation of actual current paid work and chemistry.
        super().before_signals()
        if self.clearance is not None:
            for p in self.clearance.occupied_positions():
                assert self.f.compartments.compartment_at(p) is None
            self.clearance.step()
            # Actual newly deposited samples all remain outside cells.
            for p in self.clearance.occupied_positions():
                assert self.f.compartments.compartment_at(p) is None
    def step(self,motion=False,signal=True):
        result=super().step(motion=motion,signal=signal)
        if self.clearance is not None:
            assert self.f.tick==self.clearance.last_tick==self.nutrients.last_tick==self.signals.history.tick
        return result

def prepare():
    o=NativeM7()
    born=o.grow(limit=180)
    for _ in range(5):o.step(motion=False)
    o.attach_clearance()
    # One real common physical pretrial phase installs paid generic
    # clearance material and initial exterior waste. Both control and
    # intact retain exactly these actual quantities and histories.
    o.step(motion=False)
    assert all(c.inside.get(CLEARANCE,0.)>=CLEARANCE_MASS-1e-12 for c in o.f.cells)
    return o,born

def run_branch(base,ticks=20,enabled=True):
    o=deepcopy(base);f=o.f;w=o.clearance
    w.enabled=enabled
    start=f.tick;begin=w.audit();idx=len(w.records);u0=len(f.uptake_records);n0=len(o.nutrients.records)
    e0=f.audit()['usable_energy'];f0=fsum(c.inside.get('fuel',0.) for c in f.cells)
    movement=[];per_tick=[];simultaneous=0;simultaneous_three=0
    occupied_motion=0
    positions={c.id:c.position for c in f.cells}
    for _ in range(ticks):
        # The solver protects the existing actual waste positions; record
        # whether there was movement while such occupied points existed.
        occupied=w.occupied_positions()
        row,_,_=o.step(motion=True)
        moved=row['movers']>0
        current=fsum(r['amount'] for r in w.last_records)
        nutrient=fsum(r['amount'] for r in o.nutrients.last_records)
        movement.append(row)
        per_tick.append(current)
        if moved and occupied:occupied_motion+=1
        if moved and current>1e-8:simultaneous+=1
        if moved and current>1e-8 and nutrient>1e-8:simultaneous_three+=1
    end=w.audit();rows=w.records[idx:];nutrient_rows=o.nutrients.records[n0:]
    pos={c.id:c.position for c in f.cells}
    result=dict(start=start,end=f.tick,enabled=enabled,cells=len(f.cells),alive=sum(c.alive for c in f.cells),
               functional=o.functional(),unmet=sum(c.unmet_maintenance for c in f.cells),
               connected=connected(pos,edges(pos)),geometry=f.check_geometry(),
               baseline_inside_waste=begin['inside_waste'],baseline_outside_waste=begin['outside_waste'],
               inside_waste=end['inside_waste'],outside_waste=end['outside_waste'],total_waste=end['waste_total'],
               waste_produced=end['waste_expected']-begin['waste_expected'],waste_error=end['waste_error'],
               exported=fsum(r['amount'] for r in rows),export_work=fsum(r['paid'] for r in rows),
               exporting_cells=len({r['cell'] for r in rows}),export_ticks=sum(v>1e-8 for v in per_tick),
               per_tick=per_tick,exterior_capacity=EXTERIOR_CAP*len(f.reservoirs),
               all_waste_positions_exterior=all(f.compartments.compartment_at(p) is None for p in w.occupied_positions()),
               occupied_waste_motion_ticks=occupied_motion,simultaneous_motion_clearance=simultaneous,
               simultaneous_motion_clearance_nutrient=simultaneous_three,
               actual_movers=[r['movers'] for r in movement],motion_work=fsum(r['paid_total'] for r in movement),
               moving_ticks=sum(r['movers']>0 for r in movement),changed_positions=sum(pos[i]!=positions[i] for i in pos),
               nutrient_import=fsum(r['amount'] for r in nutrient_rows if r['kind']=='import'),
               nutrient_work=fsum(r['paid'] for r in nutrient_rows),
               original_uptake_cells=len({r[1] for r in f.uptake_records[u0:] if r[3]>0}),
               original_fuel_uptake=fsum(r[3] for r in f.uptake_records[u0:] if r[2]=='fuel'),
               original_fuel_uptake_cells=len({r[1] for r in f.uptake_records[u0:] if r[2]=='fuel' and r[3]>0}),
               oxidation_cells=len({r[1] for r in f.reaction_records if r[0]>start and r[2]=='fuel_oxidation'}),
               maintenance_cells=len({r['cell'] for r in f.integrated_records if r['tick']>start}),
               charge_exchange_cells=len({r['cell'] for r in f.charge.transfer_records if r['tick']>start and r['transferred']>0}),
               min_energy=min(c.energy for c in f.cells),usable_energy=f.audit()['usable_energy'],
               resident_energy=f.audit()['usable_energy']+FUEL_ENERGY*fsum(c.inside.get('fuel',0.) for c in f.cells),
               initial_resident_energy=e0+FUEL_ENERGY*f0,
               atomic_audit=atomic_audit(f.audit(),o.seed))
    return o,result

def main(ticks=20):
    o,born=prepare();print('grown',born,'common',o.f.tick,flush=True)
    for scarce in (False,True):
        b=deepcopy(o)
        if scarce:scarce_habitat(b)
        for enable in (True,False):
            _,r=run_branch(b,ticks,enable)
            print('scarce' if scarce else 'abundant',json.dumps(r,sort_keys=True),flush=True)
if __name__=='__main__':main(int(sys.argv[1]) if len(sys.argv)>1 else 20)

````

## brain6_native_m8_choice/interoceptive_choice.py

SHA-256: 8d359a60780345eb5663941d0c364589847059a4cb72eff94fedcd9546a35671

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
                      ('nutrient_work','signal_receptor_work','signal_transport_work'))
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
