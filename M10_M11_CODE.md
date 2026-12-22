# M10 actual local oxidant transport and M11 material differentiation

Complete selected actual files, with relative archive path and exact SHA-256.

## brain6_native_m10_oxidant_circulation/oxidant_transport.py

SHA-256: 391b4be66b7b847ffa67644f992ac93844371e3bebc56426129cda1c63233d1f

````python

"""Paid finite local X exchange; same M6 local gap geometry, distinct intact X-specific membrane polymer."""
from math import pi
from digital_science.selective_boundaries import SelectiveBoundary
from respiration import OXIDANT,CHANNEL,CHANNEL_MASS
from charge import clip

RESOURCE=OXIDANT  # finite neutral symbolic co-reactant, no energy content
KEEP_RESERVE=.05
FILL_TARGET=.15
MAX_PER_TICK=.12
EXPORT_COST=.06
IMPORT_COST=.06

class LocalOxidantTransport:
    def __init__(self,f,communication):
        self.f=f;self.comm=communication
        self.last_tick=f.tick
        self.patches={}   # actual exterior sample address -> latest release tick; NOT material store
        self.records=[]
        self.last_records=[]
        self._authorized=None
    def _path(self,c):
        return clip(c.boundary)*clip(c.inside.get(CHANNEL,0.)/CHANNEL_MASS) if c.alive and self.f.transport_ready(c) and c.energy>0. else 0.
    def _stock(self,pos):return self.f.world.resources.available(RESOURCE,pos,radius=.0001)
    def _volume(self,c):return 4*pi*self.comm._radius(c)**3/3.
    def _oxidant(self,c):return c.inside.get(RESOURCE,0.)
    def _move(self,c,pos,amount,inward):
        f=self.f
        if self._authorized!=(c.id,pos,inward) or f.compartments.compartment_at(pos) is not None:
            raise ValueError("local oxidant transfer requires actual current contact phase")
        self._authorized=None
        path=self._path(c);p=.8*path
        if p<=0. or amount<=1e-15:return None
        cost=IMPORT_COST if inward else EXPORT_COST
        donor=self._stock(pos) if inward else max(0.,self._oxidant(c)-KEEP_RESERVE)
        request=min(amount,donor/p,c.energy/(cost*p))
        if request<=1e-15:return None
        b=SelectiveBoundary(str(c.id),{RESOURCE:p})
        e=b.transfer(RESOURCE,pos if inward else c.position,c.position if inward else pos,request)
        paid=f.spend(c.id,e.transferred*cost,'local oxidant uptake' if inward else 'local oxidant export')
        assert abs(paid-e.transferred*cost)<1e-12
        assert abs(c.chemical.outside.get(RESOURCE,0.))<1e-12
        before=self._oxidant(c)
        c.chemical.set_permeability(RESOURCE,p)
        if inward:
            stock=f.world.resources.consume(RESOURCE,pos,e.transferred,radius=.0001,source_id=str(c.id),timestamp=f.tick)
            assert abs(stock-e.transferred)<1e-12
            c.chemical.add_outside(RESOURCE,stock)
            q=c.chemical.transport_in(RESOURCE,request)
            residual=c.chemical.outside.pop(RESOURCE,0.)
            if residual:f.world.resources.deposit(RESOURCE,pos,residual,source_id=str(c.id),
                timestamp=f.tick,reason='return blocked oxidant share')
        else:
            q=c.chemical.transport_out(RESOURCE,request)
            stored=c.chemical.outside.pop(RESOURCE,0.)
            assert abs(q-stored)<1e-12
            f.world.resources.deposit(RESOURCE,pos,q,source_id=str(c.id),timestamp=f.tick,
                                       reason='paid local oxidant secretion')
            self.patches[pos]=f.tick
        assert abs(q-e.transferred)<1e-12
        f._sync(c);f.audit()
        row=dict(tick=f.tick,cell=c.id,kind='import' if inward else 'export',
                 position=pos,amount=q,paid=paid,oxidant_before=before,oxidant_after=self._oxidant(c))
        self.records.append(row);self.last_records.append(row)
        return row
    def step(self,enabled=True):
        f=self.f;n=self.comm
        if f.tick!=self.last_tick+1 or f.p.developmental_cycle!=f.tick:
            raise ValueError('one M10 phase per actual completed M2 tick')
        self.last_tick=f.tick;self.last_records=[]
        if not enabled:return []
        n.refresh_geometry()
        # Establish actual geometric local contacts once per phase. Each
        # gap sample is addressed in the original exterior resource field.
        gap_cells={}
        neighbors={c.id:[] for c in f.cells}
        for c in f.cells:
            if not c.alive:continue
            for d in f.cells:
                if d.id<=c.id or not d.alive:continue
                pos=n._patch_between(c,d)
                if pos is None:continue
                gap_cells.setdefault(pos,set()).update((c.id,d.id))
                neighbors[c.id].append((d.id,pos));neighbors[d.id].append((c.id,pos))
        # All previously released material stays at the sample even if
        # geometry changes. Current exposed paths only can consume it.
        # Within a truly local sample the greatest actual deficit draws
        # first, without global routing or assigned direction.
        imported={c.id:0. for c in f.cells}
        for pos,t in sorted(self.patches.items()):
            if t>=f.tick or self._stock(pos)<=1e-15:continue
            recipients=[f.cells[i] for i in gap_cells.get(pos,set()) if self._path(f.cells[i])>0.]
            for c in sorted(recipients,key=lambda c:(self._oxidant(c),c.id)):
                request=min(MAX_PER_TICK-imported[c.id],max(0.,FILL_TARGET-self._oxidant(c)),self._stock(pos))
                self._authorized=(c.id,pos,True)
                row=self._move(c,pos,request,True)
                if row:imported[c.id]+=row['amount']
                if self._stock(pos)<=1e-15:break
        # Export from own finite reserve toward the strongest local
        # *intracellular concentration* drop across a geometric shared gap.
        # All receipts above settle before exports; no same-tick forwarding.
        for c in f.cells:
            if self._path(c)<=0. or self._oxidant(c)<=KEEP_RESERVE:continue
            v=self._volume(c);concentration=self._oxidant(c)/v
            offers=[]
            for j,pos in neighbors[c.id]:
                d=f.cells[j]
                if self._path(d)<=0. or self._oxidant(d)>=FILL_TARGET or self._stock(pos)>=MAX_PER_TICK:continue
                w=self._volume(d);other=self._oxidant(d)/w
                # Model preferred secretion only toward a lower real
                # concentration and lower reserve, never a target command.
                if concentration<=other or self._oxidant(c)<=self._oxidant(d)+.01:continue
                desired=(concentration-other)/(1./v+1./w)
                amount=min(.5*desired,.5*(self._oxidant(c)-self._oxidant(d)),MAX_PER_TICK-self._stock(pos),MAX_PER_TICK)
                if amount>1e-15:offers.append((amount,pos,j,concentration,other))
            if offers:
                amount,pos,j,dc,rc=max(offers)
                self._authorized=(c.id,pos,False)
                row=self._move(c,pos,amount,False)
                if row:row.update(local_gradient=dc-rc,neighbor=j)
        f.audit()
        return list(self.last_records)

````

## brain6_native_m11_transport_differentiation/differentiated_transport.py

SHA-256: debaa48c5bd2285db4c431715cdd1fcc6c5ad658bd6898adb7c705e9eecafd28

````python

"""M11 actual locally regulated, paid structural X aperture specialization.

One new experimental constitutive specialization law, not a biological cell
type. Original regulator sees recent actual directed local exchange as its
developmental signal; original M4 morphogen field can modulate existing
positive evidence. Distinct import and secretion polymers are conserved
intracellular matter. Their real amounts modify only the corresponding
local X membrane aperture. No role, cell ID, or target location assigned.
"""
from math import fsum
from charge import clip
from expression import has_inherited_template
from respiration import OXIDANT,CHANNEL,CHANNEL_MASS
from oxidant_transport import LocalOxidantTransport
from digital_science.unknown_development.developmental_genome import DevelopmentalRegulator,create_unknown_genome

IMPORT_POLYMER='local_x_import_polymer'
EXPORT_POLYMER='local_x_export_polymer'
UNIT=.04
WORK=.025
ACTIVITY_ALPHA=.25
ACTIVITY_SCALE=.025
MIN_EVIDENCE=.12

class DifferentiatedOxidantTransport(LocalOxidantTransport):
    def _permeability(self,c,inward):
        species=IMPORT_POLYMER if inward else EXPORT_POLYMER
        return self._path(c)*(.8+.2*clip(c.inside.get(species,0.)/UNIT))

class XDevelopment:
    def __init__(self,f):
        self.f=f;self.last_tick=f.tick
        self.history={};self.regulators={};self.assemblies=[]
        self.enabled=True
    def step(self,transport,development):
        f=self.f
        if f.tick!=self.last_tick+1 or f.tick!=transport.last_tick or f.tick!=development.last_tick:
            raise ValueError('one local differentiation after completed physical phase')
        self.last_tick=f.tick
        evidence={}
        for r in transport.last_records:
            if r['paid']>0.:
                key=(r['cell'],r['kind'])
                evidence[key]=evidence.get(key,0.)+r['amount']
        for c in f.cells:
            for kind,species in (('import',IMPORT_POLYMER),('export',EXPORT_POLYMER)):
                key=(c.id,kind)
                own=self.history[key]=(1.-ACTIVITY_ALPHA)*self.history.get(key,0.)+ACTIVITY_ALPHA*clip(evidence.get(key,0.)/ACTIVITY_SCALE)
                if not self.enabled or own<MIN_EVIDENCE or not c.alive or c.boundary<1. or not has_inherited_template(c):continue
                if c.inside.get(CHANNEL,0.)<CHANNEL_MASS-1e-12 or not f.transport_ready(c):continue
                if not any(transport.comm._patch_between(c,n) is not None for n in f.cells if n.id!=c.id and n.alive):continue
                # Source M4 morphogen is a normalized local regulatory proxy,
                # never a new stock or a substitute for own paid evidence.
                signal=clip(own+.5*development.morphogen.concentration[c.id])
                reg=self.regulators.get(key)
                if reg is None:reg=self.regulators[key]=DevelopmentalRegulator(create_unknown_genome())
                local=dict(energy=clip(c.energy/1.2),nutrient=clip(c.inside.get('precursor',0.)+c.inside.get('fuel',0.)),
                           developmental_signal=signal,damage_signal=float(f.p.damage[c.id]))
                caps=reg.evaluate(local).active_capabilities()
                if min(caps.get('cell_differentiation',0.),caps.get('material_transport',0.))<=0.:continue
                # Actual bounded target follows measured history, not rank or
                # cell label. Existing material persists and partitions at birth.
                need=max(0.,UNIT*own-c.inside.get(species,0.))
                work=WORK*need/UNIT
                if need>1e-12 and c.energy>=work and f._reaction(c,'native_x_'+kind+'_assembly',{'precursor':need},{species:need},work=work):
                    # Keep completed M4 regulatory readouts unchanged while
                    # syncing actual energy/material after this new reaction.
                    signal_readout=f.p.signaling[c.id];organization=f.p.organization[c.id]
                    f._sync(c)
                    f.p.signaling[c.id]=signal_readout;f.p.organization[c.id]=organization
                    self.assemblies.append(dict(tick=f.tick,cell=c.id,kind=kind,material=need,paid=work,recent=own,
                        signal=signal,differentiation=caps['cell_differentiation'],transport=caps['material_transport']))
        f.audit()

````

## brain6_native_m11_transport_differentiation/m11_integrated.py

SHA-256: 3e60a1edcd4e7f8a765890a9fcea9bf5aba19cdcc07131d67f57cb42ee555526

````python

"""M11 narrow local differentiation extension of native M10."""
from m10_integrated import NativeM10,cluster_existing_exterior
from differentiated_transport import DifferentiatedOxidantTransport,XDevelopment
class NativeM11(NativeM10):
    def __init__(self):
        super().__init__()
        self.oxidant_transport=DifferentiatedOxidantTransport(self.f,self.signals.communication)
        self.x_development=XDevelopment(self.f)
    def step(self,*a,**kw):
        result=super().step(*a,**kw)
        self.x_development.step(self.oxidant_transport,self.development)
        return result

````
