# M8 local digestion guard and integrated native driver

Complete selected actual files, with relative archive path and exact SHA-256.

## brain6_native_m8_digestion_guarded/digestion.py

SHA-256: e1c8f7e916087d93a427fcfb14653b393a58721065c0fc257c9a8b933500cf04

````python

"""Native M8 actual extracellular generic complex nutrient breakdown.

This is a symbolic material/energy adapter grounded in the original native
SpatialWorld, ProtoCell, selective boundary, funded PrimitiveMetabolism
synthesis and original AutocatalyticNetwork local concentration-dependent
reaction evaluation. No chemical element/oxygen identity, biological
enzyme protein or organ claim.
"""
from pathlib import Path
from math import fsum
from copy import deepcopy
import json
from foundation import FUEL_ENERGY
from scale_spatial import SpatialFoundation
from integrated import initial_fixture
from expression import has_inherited_template
from charge import clip
from digital_science.selective_boundaries import SelectiveBoundary
from digital_science.spatial_fields import SpatialWorld
from digital_science.autocatalytic_network import AutocatalyticNetwork

FOOD='complex_nutrient'
ENZYME='generic_digestive_catalyst'
DEBRIS='inactive_digestive_catalyst'
FOOD_ENERGY=FUEL_ENERGY*.5
ENZYME_MASS=.04
ENZYME_ASSEMBLY=.02
ENZYME_LOCAL_MIN=.02
SECRETORY_COST=.04
BATCH=.4
BASE_WORK=.065
CATALYTIC_STRENGTH=.8
MIN_FEE=.025

def atomic_food_fixture():
    seed=json.loads(Path(__file__).with_name('seed16_inner.json').read_text())
    opts=initial_fixture(16)
    for k in ('founder','founder_energy','densities'):assert opts[k]==seed[k]
    original={tuple(r['position']):r['stocks'] for r in seed['reservoirs']}
    assert original==opts['reservoirs']
    # Explicit experimental initial grouping only, not a claimed atomic
    # bond rearrangement. Pair existing generic fuel and equal precursor
    # mass into an immaterial-label-neutral composite pool, with exactly
    # the same initial chemical storage energy and no extra grant.
    reservoirs=deepcopy(original)
    for r in reservoirs.values():
        fuel=r.get('fuel',0.)
        assert r.get('precursor',0.)>=fuel
        r['precursor']-=fuel;r['fuel']=0.;r[FOOD]=2*fuel
    original_mass=fsum(fsum(r.values()) for r in original.values())
    new_mass=fsum(fsum(r.values()) for r in reservoirs.values())
    assert abs(original_mass-new_mass)<1e-12
    assert abs(fsum(r[FOOD]*FOOD_ENERGY for r in reservoirs.values())-
               fsum(r['fuel']*FUEL_ENERGY for r in original.values()))<1e-12
    opts['reservoirs']=reservoirs
    return opts,seed

class DigestionFoundation(SpatialFoundation):
    """Extend native conservation only with finite composite chemical energy."""
    def __init__(self,*a,**kw):
        self.initial_food_energy=FOOD_ENERGY*fsum(
            r.get(FOOD,0.) for r in kw.get('reservoirs',{}).values())
        assert kw.get('founder',{}).get(FOOD,0.)==0.
        super().__init__(*a,**kw)
    def audit(self):
        # Exact copied native ledger plus separate actual stored composite
        # chemical energy. The M2 source audit cannot count that new species
        # by default; original fuel chemistry is unchanged.
        matter=self.world.resources.total()+fsum(
            fsum(c.inside.values())+fsum(c.chemical.outside.values()) for c in self.cells)
        def total(k):
            return self.world.resources.total(k)+fsum(c.inside.get(k,0.)+c.chemical.outside.get(k,0.) for c in self.cells)
        fuel=total('fuel');food=total(FOOD)
        usable=fsum(c.energy for c in self.cells)
        error=matter-self.initial_mass
        energy_error=fsum((usable,FUEL_ENERGY*fuel,FOOD_ENERGY*food,self.energy_spent))-(self.initial_energy+self.initial_food_energy)
        assert abs(error)<1e-9 and abs(energy_error)<1e-9,(error,energy_error)
        out=dict(matter_error=error,energy_error=energy_error,matter=matter,usable_energy=usable,
                 stored_fuel_energy=FUEL_ENERGY*fuel,stored_complex_energy=FOOD_ENERGY*food,
                 spent=self.energy_spent)
        if self.charge is not None:out.update(self.charge.audit())
        return out

def atomic_audit(f,seed):
    a=f.audit()
    total=fsum((a['usable_energy'],a['stored_fuel_energy'],a['stored_complex_energy'],a['spent'],
               seed['bound_energy'],seed['other_retained_energy']))
    out=dict(matter_error=a['matter']-seed['audit']['input_mass'],energy_error=total-seed['audit']['input_energy'],
             charge_error=a['charge']-seed['audit']['input_charge'])
    assert max(abs(x) for x in out.values())<1e-9
    return out

class LocalDigestion:
    def __init__(self,f):
        self.f=f;self.last_tick=f.tick
        self.assembly_enabled=True;self.secretion_enabled=True;self.enabled=True
        self.assemblies=[];self.secretions=[];self.reactions=[]
        self.initial_food=f.world.resources.total(FOOD)
        # Ephemeral phase guard; no physical state, material or work.
        self._phase_tick=None;self._phase_cell=None;self._phase_attempts=set()
    def _require_phase(self,c,action,pos=None):
        f=self.f
        if (self._phase_tick!=f.tick or self.last_tick!=f.tick
                or self._phase_cell!=c.id or not 0<=c.id<len(f.cells)
                or f.cells[c.id] is not c):
            raise ValueError('digestion mutation outside its current physical cell phase')
        if pos is not None and pos not in [p for _,p in f._nearby(c)]:
            raise ValueError('digestion site is not an actual exposed local reservoir')
        key=(c.id,action)
        if key in self._phase_attempts:
            raise ValueError('one digestion action of each kind per cell per physical tick')
        self._phase_attempts.add(key)
    def _stock(self,k,pos):
        return self.f.world.resources.available(k,pos,radius=.0001)
    def _eligible(self,c):
        f=self.f
        return (c.alive and c.boundary>=1. and has_inherited_template(c) and f.transport_ready(c)
                and f.compartments.contains(str(c.id),c.position) and c.energy>0.)
    def _site(self,c):
        return next((p for _,p in self.f._nearby(c) if self._stock(FOOD,p)>1e-12),None)
    def assemble(self,c):
        self._require_phase(c,"assemble")
        f=self.f
        if not self.assembly_enabled or not self._eligible(c):return False
        reg=f.expression_regulators.get(c.id)
        if reg is None or reg.state.active_capabilities().get('material_transport',0.)<=0:return False
        missing=max(0.,ENZYME_MASS-c.inside.get(ENZYME,0.))
        if missing<=1e-12:return False
        work=ENZYME_ASSEMBLY*missing/ENZYME_MASS
        if f._reaction(c,'native_generic_catalyst_assembly',{'precursor':missing},{ENZYME:missing},work=work):
            f._sync(c);self.assemblies.append(dict(tick=f.tick,cell=c.id,amount=missing,paid=work))
            return True
        return False
    def secrete(self,c,pos):
        self._require_phase(c,"secrete",pos)
        f=self.f
        if not self.secretion_enabled or not self._eligible(c):return None
        if self._stock(ENZYME,pos)>=ENZYME_LOCAL_MIN:return None
        p=.8*clip(c.boundary)
        q=c.inside.get(ENZYME,0.)
        request=min(q/p,(ENZYME_MASS-self._stock(ENZYME,pos))/p,c.energy/(SECRETORY_COST*p))
        # Actual permeability constrains a .04 unit request.
        request=min(request,ENZYME_MASS)
        if request<=1e-15:return None
        b=SelectiveBoundary(str(c.id),{ENZYME:p})
        ev=b.transfer(ENZYME,c.position,pos,request)
        paid=f.spend(c.id,SECRETORY_COST*ev.transferred,'native catalyst secretion')
        assert abs(paid-SECRETORY_COST*ev.transferred)<1e-12
        assert abs(c.chemical.outside.get(ENZYME,0.))<1e-12
        c.chemical.set_permeability(ENZYME,p)
        amount=c.chemical.transport_out(ENZYME,request)
        released=c.chemical.outside.pop(ENZYME,0.)
        assert abs(released-amount)<1e-12 and abs(amount-ev.transferred)<1e-12
        f.world.resources.deposit(ENZYME,pos,amount,source_id=str(c.id),timestamp=f.tick,
                                  reason='actual paid catalytic material secretion')
        f._sync(c);f.audit()
        row=dict(tick=f.tick,cell=c.id,position=pos,amount=amount,paid=paid)
        self.secretions.append(row);return row
    def digest(self,c,pos):
        self._require_phase(c,"digest",pos)
        f=self.f
        if not self.enabled or not self._eligible(c) or pos not in [p for _,p in f._nearby(c)]:return None
        enzyme=self._stock(ENZYME,pos)
        if enzyme<ENZYME_LOCAL_MIN-1e-12:return None
        amount=min(BATCH,self._stock(FOOD,pos))
        if amount<=1e-15:return None
        # Source engine's default radius is broad, so execute an isolated
        # exact transaction with only the actual accessible voxel amounts.
        # Temporary copy is not authoritative material, energy, or time.
        stage=SpatialWorld()
        stage.resources.deposit(FOOD,(0,0,0),amount)
        stage.resources.deposit(ENZYME,(0,0,0),enzyme)
        stage.fields['energy'].set((0,0,0),c.energy)
        net=AutocatalyticNetwork(stage)
        # Use source concentration-dependent activation barrier, explicit
        # minimum real fee by limiting catalytic scale rather than creating
        # a fictitious catalyst input. No usable-energy release: all stored
        # composite chemical energy changes into stored fuel energy.
        strength=min(CATALYTIC_STRENGTH,(BASE_WORK-MIN_FEE)/enzyme)
        net.add_reaction('native_extracellular_breakdown',{FOOD:amount},
                         {'fuel':amount*.5,'precursor':amount*.5},
                         base_energy=BASE_WORK,energy_release=0.,catalyst=ENZYME,
                         catalytic_strength=strength,catalytic_scale=1.)
        predicted=net.evaluate('native_extracellular_breakdown',(0,0,0))
        if not predicted.occurred or predicted.progress<1.-1e-12:return None
        ev=net.execute('native_extracellular_breakdown',(0,0,0))
        assert ev.occurred and abs(ev.progress-1.)<1e-12
        assert abs(stage.resources.total(FOOD))<1e-12
        assert abs(stage.resources.total('fuel')-amount*.5)<1e-12
        assert abs(stage.resources.total('precursor')-amount*.5)<1e-12
        assert abs(stage.resources.total(ENZYME)-enzyme)<1e-12
        assert abs(ev.energy_released)<1e-12 and ev.energy_consumed>=MIN_FEE-1e-12
        paid=f.spend(c.id,ev.energy_consumed,'native local catalytic breakdown')
        assert abs(paid-ev.energy_consumed)<1e-12
        used=f.world.resources.consume(FOOD,pos,amount,radius=.0001,source_id=str(c.id),timestamp=f.tick)
        assert abs(used-amount)<1e-12
        for k in ('fuel','precursor'):
            q=stage.resources.total(k)
            f.world.resources.deposit(k,pos,q,source_id=str(c.id),timestamp=f.tick,
                                      reason='paid local conserved composite breakdown')
        f._sync(c);f.audit()
        row=dict(tick=f.tick,cell=c.id,position=pos,consumed=used,fuel=amount*.5,precursor=amount*.5,
                 paid=paid,catalyst=enzyme,required_without_catalyst=BASE_WORK)
        self.reactions.append(row);self.audit()
        return row
    def step(self):
        f=self.f
        if f.tick!=self.last_tick+1 or f.p.developmental_cycle!=f.tick:
            raise ValueError('one digestion phase per actual native tick')
        self.last_tick=f.tick
        if not self.enabled:return []
        rows=[]
        self._phase_tick=f.tick;self._phase_attempts=set()
        try:
            for c in f.cells:
                self._phase_cell=c.id
                if not self._eligible(c):continue
                pos=self._site(c)
                if pos is None:continue
                # Local need: if actual site already stores excess usable fuel
                # and the organism's local fuel reserve is sufficient, no
                # needless digestion. A bounded sample batch, no global supply.
                if self._stock('fuel',pos)>=.6 and c.inside.get('fuel',0.)>=.5:continue
                if self._stock(ENZYME,pos)<ENZYME_LOCAL_MIN:
                    self.assemble(c);self.secrete(c,pos)
                row=self.digest(c,pos)
                if row:rows.append(row)
            f.audit();self.audit()
            return rows
        finally:
            self._phase_tick=None;self._phase_cell=None;self._phase_attempts=set()
    def audit(self):
        f=self.f
        remaining=f.world.resources.total(FOOD)
        consumed=fsum(r['consumed'] for r in self.reactions)
        fuel=fsum(r['fuel'] for r in self.reactions)
        precursor=fsum(r['precursor'] for r in self.reactions)
        error=remaining+consumed-self.initial_food
        assert abs(error)<1e-9 and abs(consumed-fuel-precursor)<1e-9
        assert abs(consumed*FOOD_ENERGY-fuel*FUEL_ENERGY)<1e-9
        return dict(initial_food=self.initial_food,remaining=remaining,consumed=consumed,
                    fuel_created=fuel,precursor_created=precursor,food_error=error,
                    enzyme_mass=fsum(c.inside.get(ENZYME,0.) for c in f.cells)+f.world.resources.total(ENZYME))

````

## brain6_native_m8_integrated_guarded/m8_integrated.py

SHA-256: 9380aff306201258bc88c71401a29c190a89440b90d5aa39511fa358b14a2690

````python

"""One fresh native M8 body: complex nutrient breakdown plus discrete choice.

Construct all existing source-native physical mechanisms around a single
DigestionFoundation from the actual finite atom-derived seed, with zero
initial free exterior fuel. No alternate body is built or retained.
"""
from interoceptive_choice import NativeM8,ChoiceMotion
from digestion import DigestionFoundation,LocalDigestion,atomic_food_fixture,atomic_audit,FOOD
from autonomous_signals import AutonomousSignals
from m4_integrated import SwitchableCoupling
from tissue_native import NativeDifferentiation
from digestion_episodes import DigestionEpisodeHistory
from m5_integrated import IntegratedMotion
from nutrient_transport import LocalNutrientTransport

class NativeM8Integrated(NativeM8):
    def __init__(self):
        opts,self.seed=atomic_food_fixture()
        self.f=DigestionFoundation(**opts)
        self.signals=AutonomousSignals(self.f,history=True)
        self.signals.communication=SwitchableCoupling(self.f)
        self.signals.history=DigestionEpisodeHistory(self.f,self.signals.communication)
        self.development=NativeDifferentiation(self.f)
        self.motion=IntegratedMotion(self.f)
        self.nutrients=LocalNutrientTransport(self.f,self.signals.communication)
        self.clearance=None
        self.digestion=LocalDigestion(self.f)
        self.target=16
        self.transport_enabled=True
        self.local_records=[]

    def before_signals(self):
        # Inherited physical step and optional motion already completed.
        # Original finite reservoir coords protect catalyst and complex stock.
        d=self.digestion
        sources=(('reaction',d.reactions),('secretion',d.secretions),('assembly',d.assemblies))
        start=[len(rows) for _,rows in sources]
        d.step()
        super().before_signals()
        n=self.signals.communication
        n.local_digestion_records=[dict(r,kind=kind) for (kind,rows),idx in zip(sources,start) for r in rows[idx:]]
        n.local_waste_records=self.clearance.last_records if self.clearance is not None else []
        n.local_digestion_tick=self.f.tick

    def step(self,motion=False,signal=True):
        result=super().step(motion=motion,signal=signal)
        f=self.f
        assert f.tick==self.digestion.last_tick==self.nutrients.last_tick==self.signals.last_tick==self.signals.history.tick==self.development.last_tick
        atomic_audit(f,self.seed)
        return result

````

## brain6_native_m8_digestion_guarded/test_digestion_guards.py

SHA-256: dbad48660766b714d9a0814141ce9948764718ca587798868178a8df9735f130

````python

"""Negative helper access tests, with normal physical phase still active."""
import unittest
from copy import deepcopy
from digestion import DigestionFoundation,LocalDigestion,atomic_food_fixture,atomic_audit,ENZYME

def sample(cls=LocalDigestion):
    opts,seed=atomic_food_fixture()
    f=DigestionFoundation(**opts);d=cls(f)
    return f,d,seed

def witness(f,d):
    return (f.status(),f.audit(),deepcopy(f.spent_by_reason),deepcopy(d.assemblies),
            deepcopy(d.secretions),deepcopy(d.reactions),
            deepcopy(f.world.resources.changes))
class CheckedDigestion(LocalDigestion):
    """Adversarial helper calls during actual phase, not a fake phase token."""
    def __init__(self,f):
        super().__init__(f);self.rejected_remote=0;self.rejected_repeat=0
    def secrete(self,c,pos):
        before=witness(self.f,self)
        try:super().secrete(c,(.9025,.9025,.9025))
        except ValueError as e:
            assert 'exposed local reservoir' in str(e);self.rejected_remote+=1
        else:raise AssertionError('remote secretion unexpectedly accepted')
        assert before==witness(self.f,self)
        return super().secrete(c,pos)
    def digest(self,c,pos):
        row=super().digest(c,pos)
        before=witness(self.f,self)
        try:super().digest(c,pos)
        except ValueError as e:
            assert 'one digestion action' in str(e);self.rejected_repeat+=1
        else:raise AssertionError('repeated digestion unexpectedly accepted')
        assert before==witness(self.f,self)
        return row
class GuardTests(unittest.TestCase):
    def test_public_helpers_reject_outside_completed_phase(self):
        f,d,seed=sample()
        for _ in range(3):f.step();d.step()
        c=f.cells[0];pos=d.reactions[-1]['position']
        before=witness(f,d)
        for fn,args in ((d.assemble,(c,)),(d.secrete,(c,pos)),(d.secrete,(c,(.9025,.9025,.9025))),(d.digest,(c,pos))):
            with self.assertRaisesRegex(ValueError,'outside its current physical cell phase'):fn(*args)
            self.assertEqual(witness(f,d),before)
        with self.assertRaisesRegex(ValueError,'one digestion phase'):d.step()
        self.assertEqual(witness(f,d),before)
        atomic_audit(f,seed)
    def test_remote_and_duplicate_rejected_inside_real_phase(self):
        f,d,seed=sample(CheckedDigestion)
        for _ in range(8):f.step();d.step()
        self.assertGreater(d.rejected_remote,0);self.assertGreater(d.rejected_repeat,0)
        self.assertTrue(d.secretions);self.assertTrue(d.reactions)
        for r in d.secretions:
            self.assertIn(r['position'],f.reservoirs)
        atomic_audit(f,seed)
        print('actual phase negative rejections',d.rejected_remote,d.rejected_repeat,'real reactions',len(d.reactions))
if __name__=='__main__':unittest.main()

````
