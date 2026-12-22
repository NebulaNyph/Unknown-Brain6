# Paid actual local nutrient redistribution

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_m6_local_transport/nutrient_transport.py`

SHA-256: `a593f03590cee7f1fd36a3c6f9984f211cc4f878b782344b1b2ba78e5a75c18c`

```python
"""Native M6 local fueled nutrient redistribution.

Active source membrane export down an actual adjacent intracellular fuel
concentration gradient and paid recipient uptake from the finite exposed
extracellular gap. No extra material reservoir (only ResourceField voxels),
no global distribution or assigned relay/circulatory roles. Export requires
donor reserve and both local membrane transport paths. Every cell uses the
same rule. Local uptake may pump uphill, spending actual energy.
"""
from math import pi,fsum,isfinite
from digital_science.selective_boundaries import SelectiveBoundary
from expression import POLYMER,TRANSPORT_MIN
from charge import clip

RESOURCE='fuel'  # original energy-bearing chemical species, no fake tracer
KEEP_RESERVE=.20
FILL_TARGET=.70
MAX_PER_TICK=.10
EXPORT_COST=.06
IMPORT_COST=.06

class LocalNutrientTransport:
    def __init__(self,f,communication):
        self.f=f;self.comm=communication
        self.last_tick=f.tick
        self.patches={}   # actual exterior sample address -> latest release tick; NOT material store
        self.records=[]
        self.last_records=[]
    def _path(self,c):
        return clip(c.boundary)*clip(c.inside.get(POLYMER,0.)/TRANSPORT_MIN) if c.alive and self.f.transport_ready(c) and c.energy>0. else 0.
    def _stock(self,pos):return self.f.world.resources.available(RESOURCE,pos,radius=.0001)
    def _volume(self,c):return 4*pi*self.comm._radius(c)**3/3.
    def _fuel(self,c):return c.inside.get(RESOURCE,0.)
    def _move(self,c,pos,amount,inward):
        f=self.f;path=self._path(c);p=.8*path
        if p<=0. or amount<=1e-15:return None
        cost=IMPORT_COST if inward else EXPORT_COST
        donor=self._stock(pos) if inward else max(0.,self._fuel(c)-KEEP_RESERVE)
        request=min(amount,donor/p,c.energy/(cost*p))
        if request<=1e-15:return None
        b=SelectiveBoundary(str(c.id),{RESOURCE:p})
        e=b.transfer(RESOURCE,pos if inward else c.position,c.position if inward else pos,request)
        paid=f.spend(c.id,e.transferred*cost,'local nutrient uptake' if inward else 'local nutrient export')
        assert abs(paid-e.transferred*cost)<1e-12
        assert abs(c.chemical.outside.get(RESOURCE,0.))<1e-12
        before=self._fuel(c)
        c.chemical.set_permeability(RESOURCE,p)
        if inward:
            stock=f.world.resources.consume(RESOURCE,pos,e.transferred,radius=.0001,source_id=str(c.id),timestamp=f.tick)
            assert abs(stock-e.transferred)<1e-12
            c.chemical.add_outside(RESOURCE,stock)
            q=c.chemical.transport_in(RESOURCE,request)
            residual=c.chemical.outside.pop(RESOURCE,0.)
            if residual:f.world.resources.deposit(RESOURCE,pos,residual,source_id=str(c.id),
                timestamp=f.tick,reason='return blocked nutrient share')
        else:
            q=c.chemical.transport_out(RESOURCE,request)
            stored=c.chemical.outside.pop(RESOURCE,0.)
            assert abs(q-stored)<1e-12
            f.world.resources.deposit(RESOURCE,pos,q,source_id=str(c.id),timestamp=f.tick,
                                       reason='paid local nutrient secretion')
            self.patches[pos]=f.tick
        assert abs(q-e.transferred)<1e-12
        f._sync(c);f.audit()
        row=dict(tick=f.tick,cell=c.id,kind='import' if inward else 'export',
                 position=pos,amount=q,paid=paid,fuel_before=before,fuel_after=self._fuel(c))
        self.records.append(row);self.last_records.append(row)
        return row
    def step(self):
        f=self.f;n=self.comm
        if f.tick!=self.last_tick+1 or f.p.developmental_cycle!=f.tick:
            raise ValueError('one M6 phase per actual completed M2 tick')
        self.last_tick=f.tick;self.last_records=[]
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
            for c in sorted(recipients,key=lambda c:(self._fuel(c),c.id)):
                request=min(MAX_PER_TICK-imported[c.id],max(0.,FILL_TARGET-self._fuel(c)),self._stock(pos))
                row=self._move(c,pos,request,True)
                if row:imported[c.id]+=row['amount']
                if self._stock(pos)<=1e-15:break
        # Export from own finite reserve toward the strongest local
        # *intracellular concentration* drop across a geometric shared gap.
        # All receipts above settle before exports; no same-tick forwarding.
        for c in f.cells:
            if self._path(c)<=0. or self._fuel(c)<=KEEP_RESERVE:continue
            v=self._volume(c);concentration=self._fuel(c)/v
            offers=[]
            for j,pos in neighbors[c.id]:
                d=f.cells[j]
                if self._path(d)<=0. or self._fuel(d)>=FILL_TARGET or self._stock(pos)>=MAX_PER_TICK:continue
                w=self._volume(d);other=self._fuel(d)/w
                # Model preferred secretion only toward a lower real
                # concentration and lower reserve, never a target command.
                if concentration<=other or self._fuel(c)<=self._fuel(d)+.01:continue
                desired=(concentration-other)/(1./v+1./w)
                amount=min(.5*desired,.5*(self._fuel(c)-self._fuel(d)),MAX_PER_TICK-self._stock(pos),MAX_PER_TICK)
                if amount>1e-15:offers.append((amount,pos,j,concentration,other))
            if offers:
                amount,pos,j,dc,rc=max(offers)
                row=self._move(c,pos,amount,False)
                if row:row.update(local_gradient=dc-rc,neighbor=j)
        f.audit()
        return list(self.last_records)
```
