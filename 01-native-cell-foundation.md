# Native cell foundations, chemistry and expression

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_foundation_m2_scale4096_candidate/foundation.py`

SHA-256: `b507b9beb8848f22996f6cfc6a7f7d9ff4a67096f2f1403a91cfb8bdc181b021`

```python
"""Brain 6, new native developmental proof, not a legacy body or brain.

This uses archive-identical original Unknown source modules. It is a small
conserved coupling experiment with generic chemical species; no anatomical
role assignments or claims of biological/conscious operation. Cell chemical
inventories are authoritative in ProtoCell, while exterior matter is held
in one finite SpatialWorld ResourceField. Packed CellularPopulation fields
are normalized developmental measurements rather than extra mass.
"""
from __future__ import annotations

from dataclasses import dataclass
from math import dist, fsum, isfinite
from typing import Dict

from digital_science.proto_cell import ProtoCell
from digital_science.primitive_metabolism import PrimitiveMetabolism
from digital_science.replication_templating import ReplicationSystem
from digital_science.spatial_fields import SpatialWorld, ResourceField
from spatial_cache import CachedCompartmentSystem as CompartmentSystem
from digital_science.selective_boundaries import SelectiveBoundary
from digital_science.unknown_development.developmental_seed import DevelopmentalSeed, create_unknown_seed
from digital_science.unknown_development.cellular_origin import CellularOrigin
from digital_science.unknown_development.developmental_genome import create_unknown_genome
from exact_regulator import ExactRegulator as DevelopmentalRegulator
from digital_science.unknown_development.cellular_population import CellularPopulation

ORIGIN=(.5,.5,.5)
RESOURCE_CELL_SIZE=.005
LOCAL_REACH=.035
SOURCE_RADIUS_CAP=.0045
# Finite stock initially distributed among physical bins; no refills.
RESERVOIRS=tuple(tuple(.5 + (.0225*sign if j==axis else .0025) for j in range(3))
                 for axis in range(3) for sign in (-1,1))
FUEL_ENERGY=2.
DIVISION_WORK=.15
REPLICATION_WORK=.12
MAINTENANCE=.015

def clip(x):
    return min(1.,max(0.,x))


@dataclass
class NativeCell:
    id: int
    parent_id: int
    position: tuple[float,float,float]
    chemical: ProtoCell
    pattern: str
    alive: bool=True
    age: int=0
    last_work: float=0.
    unmet_maintenance: int=0

    @property
    def energy(self): return self.chemical.energy
    @property
    def inside(self): return self.chemical.inside
    @property
    def boundary(self): return self.inside.get("boundary_polymer",0.)
    @property
    def template(self): return self.inside.get("copy:"+self.pattern,0.)


class Foundation:
    resource_field_class=ResourceField
    def __init__(self,seed=41,founder_energy=.65,medium=None,capacity=8,founder=None,reservoirs=None):
        self.pattern="|".join(create_unknown_seed().template)
        if type(capacity) is not int or capacity<1 or capacity>4096:
            raise ValueError("Choose 1–4096 experimental native cells")
        self.capacity=capacity
        self.seed=seed
        self.tick=0
        self.world=SpatialWorld()
        self.world.resources=self.resource_field_class(cell_size=RESOURCE_CELL_SIZE)
        self.compartments=CompartmentSystem(self.world)
        self.cells=[]
        self.p=CellularPopulation(1,capacity,seed)
        self.regulator=DevelopmentalRegulator(create_unknown_genome())
        self.population=self.p  # generic native packed developmental substrate
        self.energy_spent=0.
        self._spent_compensation=0.
        self.spent_by_reason={}
        self.reaction_records=[]
        self.copy_records=[]
        self.births=[]
        self.uptake_records=[]
        # Finite founder seed: a real parent template, two generic soluble
        # inventories and initial usable energy, declared before construction.
        # These quantities are experiment initial conditions, not claims
        # that the source factory itself makes these chemical species.
        founder={"precursor":1.20,"copy:"+self.pattern:1.} if founder is None else dict(founder)
        if medium is None and reservoirs is None:
            medium={"precursor":3.0*capacity,"fuel":4.5*capacity,
                    "substrate:"+self.pattern:float(capacity)}
        if reservoirs is not None and medium is not None:
            raise ValueError("Provide either explicit spatial reservoirs or finite generic medium, not both")
        for k,v in founder.items():
            if not isfinite(v) or v<0.: raise ValueError("stocks must be finite nonnegative")
        if not isfinite(founder_energy) or founder_energy<0.:
            raise ValueError("invalid founder energy")
        if reservoirs is None:
            # Explicit finite experiment resource quota distributed once.
            for v in medium.values():
                if not isfinite(v) or v<0.: raise ValueError("stocks must be finite nonnegative")
            reservoirs={position:{k:v/len(RESERVOIRS) for k,v in medium.items()} for position in RESERVOIRS}
        self.reservoirs=[]
        for position,stocks in reservoirs.items():
            position=tuple(position)
            if len(position)!=3 or any(not isfinite(v) for v in position):
                raise ValueError("invalid local reservoir position")
            # ResourceField stores at bin centers. Normalize coordinates to
            # the actual stored bin, and reject duplicate bins or initial
            # overlap with founder compartment; no duplicate stock.
            cell=self.world.resources._cell(position)
            center=tuple((i+.5)*RESOURCE_CELL_SIZE for i in cell)
            if center in self.reservoirs or dist(center,ORIGIN)<=SOURCE_RADIUS_CAP:
                raise ValueError("duplicate or overlapping reservoir voxel")
            self.reservoirs.append(center)
            for k,v in stocks.items():
                if not isfinite(v) or v<0.: raise ValueError("stocks must be finite nonnegative")
                self.world.resources.deposit(k,center,v)
        self.reservoirs.sort()
        self.initial_mass=fsum(founder.values())+self.world.resources.total()
        self.initial_energy=founder_energy+FUEL_ENERGY*(
            self.world.resources.total("fuel")+founder.get("fuel",0.))
        # Source CellularOrigin transfers source seed into actual ProtoCell
        # and clears its old resource and energy stores.
        ds=DevelopmentalSeed("unknown_brain6_founder",position=ORIGIN,
            matter=fsum(founder.values()),energy=founder_energy,
            internal_resources=founder.copy(),template=tuple(create_unknown_seed().template))
        self.origin=CellularOrigin(ds)
        pc=self.origin.form_cell("0")
        self.cells.append(NativeCell(0,-1,ORIGIN,pc,self.pattern))
        assert ds.internal_resources=={} and ds.energy==0.
        self.p.x[0],self.p.y[0],self.p.z[0]=ORIGIN
        self.compartments.add_compartment("0",ORIGIN,SOURCE_RADIUS_CAP)
        self._sync(self.cells[0])

    def neighbors(self,cell_id):
        c=self.cells[cell_id]
        return tuple(p.id for p in self.cells if p.id!=c.id and p.alive and c.alive
                     and dist(c.position,p.position)<=.03)

    def _accumulate_spent(self,amount):
        corrected=amount-self._spent_compensation
        new=self.energy_spent+corrected
        self._spent_compensation=(new-self.energy_spent)-corrected
        self.energy_spent=new

    def spend(self,cell_id,amount,reason):
        if not isfinite(amount) or amount<0: raise ValueError("nonnegative finite work")
        c=self.cells[cell_id]
        paid=min(c.chemical.energy,amount) if c.alive else 0.
        c.chemical.energy-=paid
        self._accumulate_spent(paid)
        self.spent_by_reason[reason]=self.spent_by_reason.get(reason,0.)+paid
        c.last_work+=paid
        return paid

    def _record_spent(self,cell,amount,reason):
        # For work already consumed in one original source reaction.
        self._accumulate_spent(amount)
        self.spent_by_reason[reason]=self.spent_by_reason.get(reason,0.)+amount
        cell.last_work+=amount

    def _reaction(self,c,rid,reactants,products,work=0.,release=0.):
        """Execute original reaction engine only at full feasible progress.

        Original engine admits partial matter conversion but releases the
        entire configured energy; the wrapper refuses partial events and
        checks each declared reaction also balances chemical mass and stored
        fuel energy. Nothing is minted by missing reactants.
        """
        assert abs(fsum(reactants.values())-fsum(products.values()))<1e-12
        assert abs(release-FUEL_ENERGY*(reactants.get("fuel",0.)-
                                       products.get("fuel",0.)))<1e-12
        chemistry=PrimitiveMetabolism(c.energy)
        for k,v in c.inside.items():chemistry.add_resource(k,v)
        chemistry.add_reaction(rid,reactants,products,work,release)
        o=chemistry.evaluate(rid)
        if not o.occurred or o.progress<1.:
            return False
        event=chemistry.execute(rid)
        assert event.occurred and event.progress==1.
        c.chemical.inside=chemistry.resources.copy()
        c.chemical.energy=chemistry.energy
        self._record_spent(c,event.energy_consumed,rid)
        self.reaction_records.append((self.tick,c.id,rid,event.progress,
                                      event.energy_released,event.energy_consumed))
        return True

    def _make_boundary(self,c):
        if c.boundary>=2.:return
        # One generic intermediate and one polymer, no named organelles.
        if c.inside.get("intermediate",0.)<1.:
            self._reaction(c,"assemble_intermediate",{"precursor":1.},
                           {"intermediate":1.},work=.06)
        self._reaction(c,"assemble_boundary_polymer",{"intermediate":1.},
                       {"boundary_polymer":1.},work=.08)

    def _nearby(self,c):
        return sorted((dist(c.position,pos),pos) for pos in self.reservoirs if dist(c.position,pos)<=LOCAL_REACH and self.compartments.compartment_at(pos) is None)

    def _uptake(self,c,resource,request):
        # Only a physically synthesized selective boundary can participate.
        # Source CompartmentSystem geometrically contains its cell; exterior
        # finite medium must be outside all compartments and near the cell.
        if c.boundary<1. or not c.alive:return 0.
        if not self.compartments.contains(str(c.id),c.position):
            return 0.
        # Inspect only explicitly nearby spatial parcels; no omniscient
        # shared stock, teleported supplies or transfer through other cells.
        # Each local parcel is considered in distance order and only once.
        remaining=max(0.,request)
        total=0.
        membrane=SelectiveBoundary(str(c.id),{resource:.8})
        permitted=membrane.permeability(resource)
        nearby=self._nearby(c)
        for _,pos in nearby:
            if remaining<=1e-15: break
            available=self.world.resources.available(resource,pos,radius=.0001)
            if available<=0.:continue
            staged=self.world.resources.consume(resource,pos,
                       min(available,remaining),radius=.0001,
                       source_id=str(c.id),timestamp=self.tick)
            if not staged: continue
            transfer=membrane.transfer(resource,pos,c.position,staged)
            c.chemical.add_outside(resource,staged)
            c.chemical.set_permeability(resource,permitted)
            moved=c.chemical.transport_in(resource,staged)
            assert abs(moved-transfer.transferred)<1e-12
            blocked=c.chemical.outside.pop(resource,0.)
            if blocked:
                self.world.resources.deposit(resource,pos,blocked,
                    source_id=str(c.id),timestamp=self.tick,reason="boundary retained exterior share")
            self.uptake_records.append((self.tick,c.id,resource,moved,pos))
            remaining-=staged
            total+=moved
        return total

    def _copy_template(self,c):
        if c.template<1. or c.template>=2. or c.energy<REPLICATION_WORK:return False
        k="substrate:"+c.pattern
        s=ReplicationSystem()
        s.add_template(str(c.id),c.pattern,catalytic_strength=min(1.,c.template))
        s.add_substrate(k,c.inside.get(k,0.))
        e=s.execute(str(c.id))
        if not e.occurred:return False
        # The source template is catalytic information backed by one actual
        # stored copy; the new product comes from complementary material.
        c.inside[k]=s.substrates[k]
        c.inside["copy:"+c.pattern]=c.template+s.product_count(str(c.id))
        paid=self.spend(c.id,REPLICATION_WORK,"template_copy")
        assert paid==REPLICATION_WORK
        self.copy_records.append((self.tick,c.id,e.copies_created,e.substrate_consumed))
        return True

    def _sync(self,c):
        p=self.p;i=c.id
        p.alive[i]=int(c.alive)
        p.energy[i]=clip(c.energy/1.2)
        p.nutrient[i]=clip(c.inside.get("precursor",0.)+c.inside.get("fuel",0.))
        p.age[i]=c.age
        p.metabolism[i]=min(1.,c.boundary,c.template) if c.alive else 0.
        p.signaling[i]=min(1.,c.boundary) if c.alive else 0.
        p.organization[i]=min(1.,c.boundary/2.) if c.alive else 0.
        # No neural or organ identities assigned.

    def _seed_daughter(self,parent_id,child_id):
        mother=self.cells[parent_id]
        # Actual parent resources/energy divided exactly once. Source native
        # packed array already split its normalized measurements, which are
        # overwritten with the true chemical partition readout afterwards.
        assert mother.boundary>=2. and mother.template>=2.
        assert self.spend(parent_id,DIVISION_WORK,"division")==DIVISION_WORK
        funded={}
        for k,v in list(mother.inside.items()):
            half=v/2.
            funded[k]=half
            mother.inside[k]-=half
        energy=mother.energy/2.
        mother.chemical.energy-=energy
        pos=(float(self.p.x[child_id]),float(self.p.y[child_id]),float(self.p.z[child_id]))
        assert dist(mother.position,pos)>0., "native symmetry break failed"
        ds=DevelopmentalSeed("daughter_"+str(child_id),position=pos,
              matter=fsum(funded.values()),energy=energy,
              internal_resources=funded,template=tuple(self.pattern.split("|")))
        origin=CellularOrigin(ds)
        pc=origin.form_cell(str(child_id))
        assert ds.energy==0. and ds.internal_resources=={}
        self.cells.append(NativeCell(child_id,parent_id,pos,pc,self.pattern))
        # No overlapping geometric compartments. Source division places
        # daughters near parent; this temporary proof's tiny compartment
        # radii derive from their actual separation, not anatomical layout.
        self._sync(mother);self._sync(self.cells[child_id])
        self.births.append((self.tick,child_id,parent_id,pos))

    def _rebuild_compartments(self):
        # All native cell positions remain authoritative. Radius is at most
        # .45 nearest-neighbor distance, capped by the source division
        # displacement scale; the proxy interiors cannot overlap.
        for c in self.cells:
            spacing=min((dist(c.position,other.position) for other in self.cells
                         if other.id!=c.id),default=SOURCE_RADIUS_CAP/.45)
            assert spacing>0., "coincident living native centers"
            self.compartments.add_compartment(str(c.id),c.position,
                                              min(SOURCE_RADIUS_CAP,.45*spacing))
        self.check_geometry()

    def check_geometry(self):
        for i,c in enumerate(self.cells):
            own=self.compartments.compartments[str(c.id)]
            assert self.compartments.compartment_at(c.position)==str(c.id)
            for other in self.cells[i+1:]:
                another=self.compartments.compartments[str(other.id)]
                assert own.radius+another.radius<dist(c.position,other.position)
        return True

    def _before_uptake(self,c): pass

    def _after_metabolism(self,c): pass

    def _division_ready(self,c): return True

    def _damage_signal(self,c): return 0.

    def step(self):
        self.tick+=1
        p=self.p
        for c in list(self.cells):
            c.age+=1;c.last_work=0.
            # Founder still needs its first boundary even with capacity 1.
            if c.boundary<1. or len(self.cells)<self.capacity:
                self._make_boundary(c)
            self._before_uptake(c)
            if c.boundary>=1.:
                # Receptive transport is bounded by local stores. Stop
                # taking complementary substrate once this cell has its
                # duplicate. This reduces physical competition without
                # sharing distant stock or conjuring fractional copies.
                for k,q in (("precursor",.2),("fuel",.12)):
                    if c.inside.get(k,0.)<2.:
                        self._uptake(c,k,q)
                k="substrate:"+c.pattern
                if c.template<2. and len(self.cells)<self.capacity:
                    needed=max(0.,1.01-c.inside.get(k,0.))
                    if needed:
                        self._uptake(c,k,min(.25,needed/.8))
                if c.energy<2.4:
                    self._reaction(c,"fuel_oxidation",{"fuel":.1},{"waste":.1},release=.2)
                if len(self.cells)<self.capacity: self._copy_template(c)
            self._after_metabolism(c)
            maintenance=self.spend(c.id,MAINTENANCE,"maintenance")
            if maintenance<MAINTENANCE: c.unmet_maintenance+=1
            self._sync(c)
            caps=self.regulator.evaluate({"energy":p.energy[c.id],"nutrient":p.nutrient[c.id],
                "developmental_signal":min(1.,c.boundary/2.),
                "damage_signal":self._damage_signal(c)}).active_capabilities()
            permitted=(c.alive and c.boundary>=2. and c.template>=2. and c.energy>=1.2+DIVISION_WORK and self._division_ready(c))
            p.replication[c.id]=caps.get("cell_replication",0.) if permitted else 0.
        # Original readiness accumulator, threshold, lineage and native
        # local daughter position; never force a child to fill a role quota.
        old=len(self.cells)
        born=p._divide(1.)
        assert 0<=born<=old and old+born<=p.capacity
        for child in range(old,old+born):
            self._seed_daughter(int(p.parent_lineage_id[child]),child)
        if born:self._rebuild_compartments()
        p.developmental_cycle+=1
        self.world.advance(1.)
        self.audit()
        return born

    def audit(self):
        matter=self.world.resources.total()+fsum(
            fsum(c.inside.values())+fsum(c.chemical.outside.values()) for c in self.cells)
        fuel=self.world.resources.total("fuel")+fsum(
            c.inside.get("fuel",0.)+c.chemical.outside.get("fuel",0.) for c in self.cells)
        usable=fsum(c.energy for c in self.cells)
        error=matter-self.initial_mass
        energy_error=usable+FUEL_ENERGY*fuel+self.energy_spent-self.initial_energy
        assert abs(error)<1e-9 and abs(energy_error)<1e-9,(error,energy_error)
        return dict(matter_error=error,energy_error=energy_error,matter=matter,
                    usable_energy=usable,stored_fuel_energy=FUEL_ENERGY*fuel,
                    spent=self.energy_spent)

    def status(self):
        return dict(tick=self.tick,cells=[dict(id=c.id,parent_id=c.parent_id,
                    position=c.position,alive=c.alive,energy=c.energy,inside=c.inside.copy(),
                    boundary=c.boundary,template=c.template,age=c.age,
                    unmet_maintenance=c.unmet_maintenance,
                    currently_funded=(c.energy>0. and c.boundary>=1.)) for c in self.cells],
                    neighbors={c.id:self.neighbors(c.id) for c in self.cells},
                    births=list(self.births),world_total=self.world.resources.total(),
                    readiness=list(self.p.division_progress[:len(self.cells)]),
                    reaction_count=len(self.reaction_records),copy_count=len(self.copy_records),
                    reservoirs=[dict(position=pos,resources={r:self.world.resources.available(r,pos,radius=.0001)
                        for r in self.world.resources.resources}) for pos in self.reservoirs],
                    audit=self.audit())


if __name__=="__main__":
    import json
    f=Foundation()
    print(json.dumps(f.status(),sort_keys=True))
    for i in range(300):
        if f.step():
            print("funded growth",json.dumps(f.status(),sort_keys=True))
        if len(f.cells)==f.capacity: break
    else: raise RuntimeError("target not reached in bounded experiment")
    for i in range(10): f.step()
    print("settled",json.dumps(f.status(),sort_keys=True))
```

## `brain6_native_foundation_m2_scale4096_candidate/expression.py`

SHA-256: `8365cdf7b0a4e896d4142a7f3fca818c1ef13141e6bfdfe6b5808e3139b823a7`

```python
"""Native founder expression proof; source engines intact, abstract chemistry.

A copied template is a physical catalytic reagent, not a command or anatomy.
Only inherited template pattern + measured regulatory state + finite material
+ usable energy permit synthesis of an actual transport component. The
component gates original selective uptake. This is not molecular transcription/
translation and not a claim of biological cells.
"""
from math import fsum,isfinite
from local_invariants import sample,after_closed
from foundation import Foundation
from digital_science.spatial_fields import SpatialWorld
from digital_science.multi_step_reactions import MultiStepReactionNetwork
from digital_science.energy_flow_reactions import EnergyFlowReactionNetwork
from digital_science.self_maintaining_network import SelfMaintainingNetwork
from digital_science.unknown_development.developmental_genome import create_unknown_genome
from exact_regulator import ExactRegulator as DevelopmentalRegulator

POS=(.5,.5,.5)
POLYMER='transport_polymer'
INTERMEDIATE='transport_intermediate'
DEBRIS='transport_debris'
UNIT=.12
WORK_STAGE=.04
WORK_ASSEMBLY=.06
WORK_REPAIR=.05
TRANSPORT_MIN=UNIT/2.
DIVISION_POLYMER_MIN=2.*TRANSPORT_MIN

def available(c,k,q): return c.inside.get(k,0.)>=q
def has_inherited_template(c):
    return ('transport' in c.pattern.split('|') and
            'maintenance' in c.pattern.split('|') and
            c.inside.get('copy:'+c.pattern,0.)>=1.)

class ExpressionFoundation(Foundation):
    """Isolated extension. Existing founder development and replication remain."""
    def __init__(self,*a,**kw):
        super().__init__(*a,**kw)
        self.expression_regulators={}
        self.expression_records=[]
    def _capabilities(self,c):
        if c.id not in self.expression_regulators:
            self.expression_regulators[c.id]=DevelopmentalRegulator(create_unknown_genome())
        return self.expression_regulators[c.id].evaluate({
            'energy':min(1.,c.energy/1.2),
            'nutrient':min(1.,c.inside.get('precursor',0.)+c.inside.get('fuel',0.)),
            'developmental_signal':min(1.,c.boundary/2.),
            'damage_signal':min(1.,c.inside.get(DEBRIS,0.)/UNIT),
        }).active_capabilities()
    @staticmethod
    def _guard(c,reactants,products,work):
        # Full batch only. Keep source's generic energy convention.
        if (not c.alive or not has_inherited_template(c) or
            c.energy < work or not all(available(c,k,q) for k,q in reactants.items())):
            return False
        if (not isfinite(work) or work<0. or
            abs(fsum(reactants.values())-fsum(products.values()))>1e-12 or
            reactants.get('fuel',0.)!=products.get('fuel',0.)):
            raise ValueError('nonconservative intracellular recipe')
        return True
    @staticmethod
    def _staged(c,reactants):
        # Copy exactly one recipe's real reactants into isolated native
        # reaction-world transaction. Never alter external world or commit
        # until the whole source-engine reaction has completed and audited.
        world=SpatialWorld()
        for k,q in reactants.items():world.resources.deposit(k,POS,q)
        world.fields['energy'].set(POS,c.energy)
        return world
    def _commit(self,c,kind,reactants,products,work):
        # Once isolated source reaction's complete transaction is verified,
        # consume real c.inside reactants, return catalyst and create product.
        # Only native actual cell spend pays the single energy debit.
        if not self._guard(c,reactants,products,work):
            raise ValueError('cell changed before commit')
        before=sample(c)
        updated=c.inside.copy()
        for k,q in reactants.items():updated[k]-=q
        for k,q in products.items():updated[k]=updated.get(k,0.)+q
        if any(v<0. for v in updated.values()): raise ValueError('negative commit')
        paid=self.spend(c.id,work,kind)
        if paid!=work: raise ValueError('native work failed')
        c.chemical.inside=updated
        self._sync(c)
        self.expression_records.append(dict(tick=self.tick,cell_id=c.id,kind=kind,
            reactants=dict(reactants),products=dict(products),work=paid,
            inherited_template='copy:'+c.pattern))
        # Event only: energy already consumed via spend(), not paid again.
        self.reaction_records.append((self.tick,c.id,kind,1.,0.,paid))
        after_closed(self,c,before,paid)
        return True
    def _stage_intermediate(self,c):
        k='copy:'+c.pattern
        r={'precursor':UNIT,k:1.}; p={INTERMEDIATE:UNIT,k:1.}
        if not self._guard(c,r,p,WORK_STAGE):return False
        w=self._staged(c,r)
        # Experimental normalized temperature and kinetic coefficients.
        # Positive rate=1.0 under declared proof condition at T=1.
        w.fields['temperature'].set(POS,1.)
        net=MultiStepReactionNetwork(w)
        net.add_reaction('template_transport_intermediate',r,p,activation_energy=0.,pre_exponential_factor=1.)
        o=net.evaluate('template_transport_intermediate',POS,1.)
        if not o.occurred or o.progress!=1.:return False
        done=net.execute('template_transport_intermediate',POS,1.)
        if not done.occurred or done.progress!=1.: raise ValueError('incomplete multi-step transaction')
        if any(abs(w.resources.total(name)-q)>1e-12 for name,q in p.items()):
            raise ValueError('staged products inconsistent')
        if abs(w.resources.total()-fsum(r.values()))>1e-12: raise ValueError('staged matter mismatch')
        return self._commit(c,'template_transport_intermediate',r,p,WORK_STAGE)
    def _assemble_polymer(self,c):
        k='copy:'+c.pattern; r={INTERMEDIATE:UNIT,k:1.}; p={POLYMER:UNIT,k:1.}
        if not self._guard(c,r,p,WORK_ASSEMBLY):return False
        w=self._staged(c,r)
        net=EnergyFlowReactionNetwork(w)
        net.add_reaction('energy_funded_transport_assembly',r,p,minimum_energy=WORK_ASSEMBLY)
        o=net.evaluate('energy_funded_transport_assembly',POS)
        if not o.occurred or o.progress!=1.:return False
        done=net.execute('energy_funded_transport_assembly',POS)
        if not done.occurred or done.progress!=1.: raise ValueError('incomplete energy transaction')
        if abs(done.energy_consumed-WORK_ASSEMBLY)>1e-12 or abs(done.energy_released)>1e-12:
            raise ValueError('staged energy mismatch')
        if any(abs(w.resources.total(name)-q)>1e-12 for name,q in p.items()):
            raise ValueError('staged products inconsistent')
        if abs(w.resources.total()-fsum(r.values()))>1e-12: raise ValueError('staged matter mismatch')
        return self._commit(c,'energy_funded_transport_assembly',r,p,WORK_ASSEMBLY)
    def _repair_polymer(self,c):
        k='copy:'+c.pattern
        r={DEBRIS:UNIT/2.,'precursor':UNIT/2.,k:1.}
        p={POLYMER:UNIT,k:1.}
        if not self._guard(c,r,p,WORK_REPAIR):return False
        net=SelfMaintainingNetwork(energy=c.energy)
        for name,q in r.items():net.add_resource(name,q)
        net.add_reaction('transport_polymer_maintenance',r,p,energy_cost=WORK_REPAIR)
        o=net.evaluate('transport_polymer_maintenance')
        if not o.occurred or o.progress!=1.:return False
        done=net.execute('transport_polymer_maintenance')
        if not done.occurred or done.progress!=1.: raise ValueError('incomplete maintenance transaction')
        if abs(net.energy-(c.energy-WORK_REPAIR))>1e-12: raise ValueError('maintenance staged energy mismatch')
        if any(abs(net.resources.get(name,0.)-q)>1e-12 for name,q in p.items()):
            raise ValueError('maintenance staged products inconsistent')
        if abs(net.total_matter()-fsum(r.values()))>1e-12: raise ValueError('maintenance staged matter mismatch')
        return self._commit(c,'transport_polymer_maintenance',r,p,WORK_REPAIR)
    def express_transport(self,c):
        if not has_inherited_template(c) or not c.alive or c.boundary<1.:return False
        caps=self._capabilities(c)
        if caps.get('material_transport',0.)<=0. or c.energy<.05:return False
        target = DIVISION_POLYMER_MIN if len(self.cells)<self.capacity else TRANSPORT_MIN
        if c.inside.get(POLYMER,0.)>=target:return False
        if c.inside.get(DEBRIS,0.)>=UNIT/2. and caps.get('boundary_maintenance',0.)>0.:
            return self._repair_polymer(c)
        # Chemical availability determines progression; no synthesis unless
        # inherited material and actual work/preconditions fund each stage.
        if c.inside.get(INTERMEDIATE,0.)>=UNIT:
            return self._assemble_polymer(c)
        return self._stage_intermediate(c)
    def expression_ready(self,c):
        # At division two physically funded daughter halves each need the
        # actual minimum transport polymer. Do not infer readiness from tags.
        return c.alive and has_inherited_template(c) and c.inside.get(POLYMER,0.)>=DIVISION_POLYMER_MIN

    def transport_ready(self,c):
        return c.alive and c.inside.get(POLYMER,0.)>=TRANSPORT_MIN

    def _before_uptake(self,c):
        super()._before_uptake(c)
        self.express_transport(c)

    def _division_ready(self,c):
        return super()._division_ready(c) and self.expression_ready(c)

    def _uptake(self,c,resource,request):
        # Experimentally define the actual transport product as necessary
        # for the source boundary transport reaction. Inherited daughter
        # material partitions naturally via existing Foundation division.
        if not self.transport_ready(c):return 0.
        return super()._uptake(c,resource,request)
```
