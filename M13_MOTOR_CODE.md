# M13 same-present paid action causal test

Complete selected actual files, with relative archive path and exact SHA-256.

## brain6_native_m13_motor_causality/m13_integrated.py

SHA-256: b90b4755c8f067dc59e2b7ca622fe4aadcf31f220e7f2b3a2d8a48ab9e9a7ac5

````python

"""M13 optional causal mask on existing native receipt-to-motor physical gain.

No new behavioral controller or altered motion solver. The existing M3/M4
physical receipt may modulate its own cell's existing local fuel sensitivity
by at most 10%. The mask is an experimental intervention on that coupling,
not a semantic command or a source of movement/energy.
"""
from m12_integrated import NativeM12

class NativeM13(NativeM12):
    def __init__(self):
        super().__init__()
        self.motor_signal_mask=set()
        self.motor_signal_records=[]
        self._record_motor_coupling=False
    def _prior_receipt_gain(self,i,r):
        actual=super()._prior_receipt_gain(i,r)
        applied=1. if i in self.motor_signal_mask else actual
        if self._record_motor_coupling:
            self.motor_signal_records.append(dict(tick=self.f.tick+1,cell=i,receipt_tick=r['tick'],
                amount=r['amount'],paid=r['paid'],receptor_paid=r['receptor_paid'],
                response=r['response'],unmasked_gain=actual,applied_gain=applied))
        return applied
    def step(self,motion=False,signal=True):
        self._record_motor_coupling=motion
        try:return super().step(motion=motion,signal=signal)
        finally:self._record_motor_coupling=False

````

## brain6_native_m13_motor_causality/test_m13.py

SHA-256: 98aef20a978cd7011196eb370b9dc6a5cb18445a1e1482b0c14b584515b7c237

````python

import unittest
from copy import deepcopy
from math import dist
from m13_integrated import NativeM13
from differentiated_signals import RELEASE_POLYMER
from communication import PATCH_REACH
from charge import POS,CHANNEL,RECEPTOR
from digestion import atomic_audit
from birth_guard import positive_exterior_samples

def find(sig,kind,i):return next(r for r in sig[kind] if r['cell']==i)

class M13Tests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        g=NativeM13()
        assert g.grow()==80
        for _ in range(5):g.step()
        a,b=deepcopy(g),deepcopy(g)
        for x in (a,b):x.charge_development.enabled=False
        c=b.f.cells[13];m=c.inside.pop(RELEASE_POLYMER)
        c.inside['inert_charge_polymer_damage']=m
        b.f.audit()
        _,sa,_=a.step();_,sb,_=b.step()
        cls.src=(find(sa,'releases',13),find(sb,'releases',13))
        assert find(sa,'receives',5)==find(sb,'receives',5)
        _,sa,_=a.step();_,sb,_=b.step()
        cls.relay=(find(sa,'receives',5),find(sb,'receives',5))
        cls.forward=(find(sa,'releases',5),find(sb,'releases',5))
        _,sa,_=a.step();_,sb,_=b.step()
        cls.sink=(find(sa,'receives',7),find(sb,'receives',7))
        cls.intact=a;cls.lesion=b
    def check(self,g):
        f=g.f
        self.assertEqual(g.functional(),16)
        self.assertEqual(sum(c.unmet_maintenance for c in f.cells),0)
        for x in atomic_audit(f,g.seed).values():self.assertLess(abs(x),1e-9)
        for k in ('matter_error','energy_error','charge_error','oxidant_error','spent_stoichiometric_error'):
            self.assertLess(abs(f.audit()[k]),1e-9)
        self.assertEqual(f.tick,f.p.developmental_cycle)
        self.assertEqual(f.tick,g.charge_development.last_tick)
        self.assertEqual(f.tick,g.x_development.last_tick)
        self.assertEqual(f.tick,g.signals.history.tick)
        self.assertTrue(f.check_geometry())
        self.assertTrue(all(f.compartments.compartment_at(p) is None for p in positive_exterior_samples(f)))
    def motor_record(self,g,i):
        return next(r for r in g.motor_signal_records if r['cell']==i)
    def test_upstream_cascade_and_same_present_motor_path(self):
        # Two real successive exposed gap transfers, one upstream-only
        # conserved material perturbation, then actual paid sink receipt.
        for x,y in (self.src,self.relay,self.forward,self.sink):
            self.assertGreater(x['amount'],y['amount'])
            self.assertGreater(x['paid'],0.)
            self.assertEqual(x['position'],y['position'])
        src,relay,forward,sink=self.src[0],self.relay[0],self.forward[0],self.sink[0]
        self.assertEqual(src['position'],relay['position'])
        self.assertEqual(forward['position'],sink['position'])
        self.assertNotEqual(src['position'],forward['position'])
        self.assertEqual(relay['tick'],src['tick']+1)
        self.assertEqual(forward['tick'],relay['tick'])
        self.assertEqual(sink['tick'],forward['tick']+1)
        self.assertGreater(self.intact.signals.communication._surface_distance(self.intact.f.cells[7],src['position']),PATCH_REACH)
        self.check(self.intact);self.check(self.lesion)
        # Exact same present actual body, history, prior physical receipt,
        # physical geometry and resource state. Mask only the existing
        # optional local coupling of that funded receipt to motor gain.
        a,b,c=deepcopy(self.intact),deepcopy(self.intact),deepcopy(self.intact)
        b.motor_signal_mask={7}
        absent=next(i for i in range(16) if c.signals.communication.last_received.get(i,{}).get('tick')!=c.f.tick)
        c.motor_signal_mask={absent}
        self.assertEqual(a.f.status(),b.f.status())
        self.assertEqual(a.signals.history.snapshot(),b.signals.history.snapshot())
        self.assertEqual(a.signals.communication.last_received,b.signals.communication.last_received)
        self.assertEqual(a.motion.traces,b.motion.traces)
        rows=[]
        for x in (a,b,c):
            row,_,_=x.step(motion=True);self.check(x);rows.append(row)
        ia,ib,ic=rows
        self.assertEqual(ia['before'],ib['before'])
        self.assertEqual(ia['local_observations'],ib['local_observations'])
        self.assertEqual(ia['movers'],16);self.assertEqual(ib['movers'],16)
        ca,cb=self.motor_record(a,7),self.motor_record(b,7)
        self.assertEqual(ca['response'],cb['response'])
        self.assertEqual(ca['receipt_tick'],88);self.assertEqual(ca['tick'],89)
        self.assertEqual(ca['amount'],sink['amount'])
        self.assertGreater(ca['receptor_paid'],0.);self.assertGreater(ca['paid'],0.)
        self.assertAlmostEqual(ca['applied_gain'],1.+.1*sink['response'])
        self.assertEqual(cb['applied_gain'],1.)
        self.assertGreater(dist(ia['after'][7],ib['after'][7]),0.)
        self.assertEqual(ia['after'],ic['after']) # no current receipt => no effect
        self.assertEqual(ia['paid'],ic['paid'])
        ra,rb=(next(q for q in row['paid'] if q['cell']==7) for row in (ia,ib))
        self.assertEqual(ra['before_energy'],rb['before_energy'])
        self.assertNotEqual(ra['paid'],rb['paid'])
        self.assertAlmostEqual(ra['paid'],ra['distance']*10.)
        self.assertAlmostEqual(rb['paid'],rb['distance']*10.)
        actual_diff=dist(ia['after'][7],ib['after'][7])
        print('source→relay→sink',[(q['tick'],q['cell'],q['amount'],l['amount']) for q,l in (self.src,self.relay,self.forward,self.sink)])
        print('same-present sink7 movement t89 gain',ca['applied_gain'],cb['applied_gain'],'distance',ra['distance'],rb['distance'],'actual position delta',actual_diff,'paid',ra['paid'],rb['paid'],'negative mask cell',absent,'exact equality',ia['after']==ic['after'])
        # The actual source-only perturbation continues through the real
        # upstream physical body; this is not a same-present motor comparison.
        lesion=deepcopy(self.lesion)
        rl,_,_=lesion.step(motion=True);self.check(lesion)
        cl=self.motor_record(lesion,7)
        self.assertEqual(cl['amount'],self.sink[1]['amount'])
        self.assertAlmostEqual(cl['applied_gain'],1.+.1*self.sink[1]['response'])
        self.assertNotEqual(cl['applied_gain'],ca['applied_gain'])
        print('source-only extended actual sink gain',cl['applied_gain'],'sink position delta',dist(ia['after'][7],rl['after'][7]),'movers',rl['movers'])
if __name__=='__main__':unittest.main()

````
