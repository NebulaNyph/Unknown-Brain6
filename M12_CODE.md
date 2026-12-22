# M12 actual directional charge differentiation and causal chain tests

Complete selected actual files, with relative archive path and exact SHA-256.

## brain6_native_m12_signal_differentiation/differentiated_signals.py

SHA-256: 5e0f3a00f55215f9481ed2797c481183055113289542aef49d05e02db08eee48

````python

"""M12 explicit funded local directional charged-parcel specialization.

Uses existing native M3 charged transfer and M4 physical coupling, original
DevelopmentalRegulator, actual paid local history and finite precursor. New
specialized material modifies physical aperture only. No neurons/regions or
semantic state injected. Current receptor path and local charge field remain
mandatory; no new electrical or chemical signal creation.
"""
from charge import POS,CHANNEL,RECEPTOR,CHANNEL_AMOUNT,RECEPTOR_AMOUNT,clip
from expression import has_inherited_template
from m4_integrated import SwitchableCoupling
from digital_science.unknown_development.developmental_genome import DevelopmentalRegulator,create_unknown_genome

RECEIPT_POLYMER='local_charge_receipt_polymer'
RELEASE_POLYMER='local_charge_release_polymer'
UNIT=.025
WORK=.018
ACTIVITY_SCALE=.0018
ALPHA=.25
MIN_OWN_HISTORY=.12

class SpecializedCommunication(SwitchableCoupling):
    def _release_permeability(self,c):
        return self._availability(c)*(.5+.25*clip(c.inside.get(RELEASE_POLYMER,0.)/UNIT))
    def _receipt_permeability(self,c,pos,response):
        base=super()._receipt_permeability(c,pos,response)
        return min(1.,base*(1.+.25*clip(c.inside.get(RECEIPT_POLYMER,0.)/UNIT)))
    def release(self,cell_id,requested=.04):
        p=self._release_permeability(self.f.cells[cell_id])
        row=super().release(cell_id,requested)
        if row:
            row['permeability']=p
            self.records[-1]['permeability']=p
        return row

class ChargeDevelopment:
    def __init__(self,f):
        self.f=f;self.last_tick=f.tick
        self.activity={};self.regulators={};self.assemblies=[]
        self.enabled=True
    def step(self,communication,development,result):
        f=self.f
        if f.tick!=self.last_tick+1 or f.tick!=development.last_tick or result['tick']!=f.tick:
            raise ValueError('one charge differentiation after completed native phase')
        self.last_tick=f.tick
        evidence={}
        for r in result['receives']+result['releases']:
            if r['paid']<=0. or (r['kind']=='receive' and r['receptor_paid']<=0.):continue
            key=(r['cell'],r['kind'])
            evidence[key]=evidence.get(key,0.)+r['amount']
        for c in f.cells:
            if not c.alive:continue
            for kind,species in (('receive',RECEIPT_POLYMER),('release',RELEASE_POLYMER)):
                key=(c.id,kind)
                own=self.activity[key]=(1.-ALPHA)*self.activity.get(key,0.)+ALPHA*clip(evidence.get(key,0.)/ACTIVITY_SCALE)
                if not self.enabled or own<MIN_OWN_HISTORY or c.boundary<1. or not has_inherited_template(c):continue
                if not f.transport_ready(c) or c.inside.get(CHANNEL,0.)<CHANNEL_AMOUNT-1e-12:continue
                if kind=='receive' and c.inside.get(RECEPTOR,0.)<RECEPTOR_AMOUNT-1e-12:continue
                if not any(communication._patch_between(c,n) is not None for n in f.cells if n.id!=c.id and n.alive):continue
                signal=clip(own+.5*development.morphogen.concentration[c.id])
                reg=self.regulators.get(key)
                if reg is None:reg=self.regulators[key]=DevelopmentalRegulator(create_unknown_genome())
                local=dict(energy=clip(c.energy/1.2),nutrient=clip(c.inside.get('precursor',0.)+c.inside.get('fuel',0.)),
                           developmental_signal=signal,damage_signal=float(f.p.damage[c.id]))
                caps=reg.evaluate(local).active_capabilities()
                if min(caps.get('material_transport',0.),caps.get('cell_differentiation',0.))<=0.:continue
                need=max(0.,UNIT*own-c.inside.get(species,0.));work=WORK*need/UNIT
                if need>1e-12 and c.energy>=work and f._reaction(c,'native_charge_'+kind+'_assembly',{'precursor':need},{species:need},work=work):
                    signal_readout=f.p.signaling[c.id];organization=f.p.organization[c.id]
                    f._sync(c);f.p.signaling[c.id]=signal_readout;f.p.organization[c.id]=organization
                    self.assemblies.append(dict(tick=f.tick,cell=c.id,kind=kind,material=need,
                        paid=work,recent=own,signal=signal,differentiation=caps['cell_differentiation'],transport=caps['material_transport']))
        f.audit()

````

## brain6_native_m12_signal_differentiation/m12_integrated.py

SHA-256: 3e6e5df995f021e82fdc87a8d24821e16184c8b7587ef5e1a78d871510e7d92a

````python

"""Native M12 on one actual M11 body, one physical clock."""
from m11_integrated import NativeM11
from differentiated_signals import SpecializedCommunication,ChargeDevelopment
from digestion_episodes import RespirationEpisodeHistory
class NativeM12(NativeM11):
    def __init__(self):
        super().__init__()
        n=SpecializedCommunication(self.f)
        self.signals.communication=n
        self.signals.history=RespirationEpisodeHistory(self.f,n)
        self.nutrients.comm=n;self.oxidant_transport.comm=n
        self.charge_development=ChargeDevelopment(self.f)
    def step(self,*a,**kw):
        result=super().step(*a,**kw)
        self.charge_development.step(self.signals.communication,self.development,result[1])
        return result

````

## brain6_native_m12_signal_differentiation/test_m12.py

SHA-256: 931b712df7802775bd7d271e5b9a01e727859c20b1aa3b68cc08b2b820103017

````python

import unittest
from math import fsum
from copy import deepcopy
from m12_integrated import NativeM12
from differentiated_signals import RECEIPT_POLYMER,RELEASE_POLYMER,UNIT,WORK
from communication import PATCH_REACH
from charge import CHANNEL,RECEPTOR,POS
from digestion import atomic_audit
from birth_guard import positive_exterior_samples

class M12Tests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        g=NativeM12()
        born=g.grow();assert born==80
        cls.grown=deepcopy(g)
        for _ in range(5):g.step()
        cls.common=g
    def check(self,g):
        f=g.f
        self.assertEqual(g.functional(),16)
        self.assertEqual(sum(c.unmet_maintenance for c in f.cells),0)
        for v in atomic_audit(f,g.seed).values():self.assertLess(abs(v),1e-9)
        for k in ('matter_error','energy_error','charge_error','oxidant_error','spent_stoichiometric_error'):
            self.assertLess(abs(f.audit()[k]),1e-9)
        self.assertEqual(f.tick,g.charge_development.last_tick)
        self.assertEqual(f.tick,g.x_development.last_tick)
        self.assertEqual(f.tick,g.signals.history.tick)
        self.assertEqual(f.tick,f.p.developmental_cycle)
        self.assertTrue(f.check_geometry())
        self.assertTrue(all(f.compartments.compartment_at(p) is None for p in positive_exterior_samples(f)))
    def test_paid_actual_structure_development_from_founder(self):
        g=self.common;rows=g.charge_development.assemblies
        self.assertEqual(len(g.f.births),15)
        self.assertGreater(len(rows),0)
        for r in rows:
            self.assertGreater(r['recent'],0.)
            self.assertGreaterEqual(r['signal'],.4)
            self.assertGreater(r['differentiation'],0.)
            self.assertGreater(r['transport'],0.)
            self.assertAlmostEqual(r['paid'],r['material']*WORK/UNIT)
            self.assertTrue(any(q['cell']==r['cell'] and q['kind']==r['kind'] and q['paid']>0. and q['tick']<=r['tick'] for q in g.signals.records))
        actual=[c.inside.get(k,0.) for c in g.f.cells for k in (RECEIPT_POLYMER,RELEASE_POLYMER)]
        self.assertGreater(len(set(actual)),3)
        self.assertTrue(all(0<=v<=UNIT+1e-12 for v in actual))
        self.assertAlmostEqual(fsum(actual),fsum(r['material'] for r in rows))
        for kind in ('receive','release'):
            self.assertAlmostEqual(fsum(r['paid'] for r in rows if r['kind']==kind),g.f.spent_by_reason['native_charge_'+kind+'_assembly'])
        self.assertTrue(any(r.get('permeability',0.)>.5 for r in g.signals.records if r['kind']=='release'))
        print('actual born80, t85',len(rows),'funded assemblies','matter',fsum(actual),'work',fsum(r['paid'] for r in rows),'unique structures',len(set(actual)))
        self.check(g)
    def test_matched_source_regulator_assembly_mask(self):
        a,b=deepcopy(self.grown),deepcopy(self.grown)
        b.charge_development.enabled=False
        first=len(a.charge_development.assemblies)
        for _ in range(5):a.step();b.step()
        self.assertGreater(len(a.charge_development.assemblies),first)
        self.assertEqual(len(b.charge_development.assemblies),first)
        self.assertGreater(fsum(c.inside.get(RELEASE_POLYMER,0.)+c.inside.get(RECEIPT_POLYMER,0.) for c in a.f.cells),
            fsum(c.inside.get(RELEASE_POLYMER,0.)+c.inside.get(RECEIPT_POLYMER,0.) for c in b.f.cells))
        self.check(a);self.check(b)
        print('matched postgrowth assembly mask',len(a.charge_development.assemblies),len(b.charge_development.assemblies))
    def test_two_hop_real_local_causal_chain(self):
        a,b=deepcopy(self.common),deepcopy(self.common)
        for x in (a,b):x.charge_development.enabled=False
        # Source13 material-specific lesion: actual intact specialization
        # converted to inert retained matter; no changes to ordinary channel,
        # receptor, local charge quantities, energy, or any other cell.
        c=b.f.cells[13];original=a.f.cells[13]
        amount=c.inside.pop(RELEASE_POLYMER);c.inside['inert_charge_polymer_damage']=amount
        self.assertGreater(amount,0.)
        for k in (CHANNEL,RECEPTOR,POS):self.assertEqual(c.inside.get(k),original.inside.get(k))
        self.assertEqual(c.energy,original.energy);self.assertEqual(c.position,original.position)
        self.assertEqual(a.signals.history.snapshot(),b.signals.history.snapshot())
        self.assertEqual(a.f.world.resources.resources,b.f.world.resources.resources)
        b.f.audit()
        def row(sig,kind,i):
            return next(r for r in sig[kind] if r['cell']==i)
        _,sa,_=a.step();_,sb,_=b.step()
        source,source_lesion=row(sa,'releases',13),row(sb,'releases',13)
        self.assertGreater(source['amount'],source_lesion['amount'])
        self.assertEqual(source['position'],source_lesion['position'])
        self.assertEqual(row(sa,'receives',5),row(sb,'receives',5)) # old material already there
        self.assertGreater(source['paid'],source_lesion['paid'])
        _,sa,_=a.step();_,sb,_=b.step()
        relay,relay_lesion=row(sa,'receives',5),row(sb,'receives',5)
        self.assertEqual(relay['position'],source['position'])
        self.assertGreater(relay['amount'],relay_lesion['amount'])
        forward,forward_lesion=row(sa,'releases',5),row(sb,'releases',5)
        self.assertNotEqual(relay['position'],forward['position'])
        self.assertEqual(forward['position'],forward_lesion['position'])
        self.assertGreater(forward['amount'],forward_lesion['amount'])
        _,sa,_=a.step();_,sb,_=b.step()
        sink,sink_lesion=row(sa,'receives',7),row(sb,'receives',7)
        self.assertEqual(sink['position'],forward['position'])
        self.assertGreater(sink['amount'],sink_lesion['amount'])
        comm=a.signals.communication
        self.assertGreater(comm._surface_distance(a.f.cells[7],source['position']),PATCH_REACH)
        self.assertTrue(comm._exposed(a.f.cells[5],source['position']))
        self.assertTrue(comm._exposed(a.f.cells[5],forward['position']))
        self.assertTrue(comm._exposed(a.f.cells[7],forward['position']))
        self.assertGreater(source['tick']+1,source['tick'])
        self.assertEqual(relay['tick'],source['tick']+1)
        self.assertEqual(forward['tick'],relay['tick'])
        self.assertEqual(sink['tick'],relay['tick']+1)
        self.check(a);self.check(b)
        print('actual source-only lesion 13→5→7',[(q['tick'],q['cell'],q['kind'],q['amount'],l['amount']) for q,l in ((source,source_lesion),(relay,relay_lesion),(forward,forward_lesion),(sink,sink_lesion))],
            'first sample to sink surface',comm._surface_distance(a.f.cells[7],source['position']))
        # Continue one real active tick; actual prior response may affect
        # physical movement but no separate causal claim about this phase.
        ma,_,_=a.step(motion=True);mb,_,_=b.step(motion=True)
        self.check(a);self.check(b)
        print('subsequent actual motion',ma['movers'],mb['movers'],'paid',ma['paid_total'],mb['paid_total'])
    def test_duplicate_phase_rejected(self):
        g=deepcopy(self.common);before=g.f.status()
        with self.assertRaises(ValueError):
            g.charge_development.step(g.signals.communication,g.development,{'tick':g.f.tick,'receives':[],'releases':[]})
        self.assertEqual(before,g.f.status())
        self.check(g)
if __name__=='__main__':unittest.main()

````
