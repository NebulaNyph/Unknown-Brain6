# M14 selected exact source
These snippets are complete files from the respective verified branches, with their SHA-256. No runtime save or private state.

## local_charge_diffusion.py
Source SHA-256: `9aa3de18adcfa2cbfcaefad0e44e512988cd7bf6c1473f652516dc85ebe8c74a`

```python
"""Passive bounded local transport of actual finite POS stock, native phase only."""
from math import dist,fsum,sqrt
from charge import POS
from digital_science.compartment_gradients import CompartmentGradientSystem
FRACTION=.15
PERMEABILITY=.5

def segment_clear(f,a,b):
    delta=tuple(y-x for x,y in zip(a,b));denom=fsum(v*v for v in delta)
    if denom<=0:return False
    for c in f.compartments.compartments.values():
        relative=tuple(x-y for x,y in zip(a,c.center))
        ratio=max(0.,min(1.,-fsum(x*y for x,y in zip(relative,delta))/denom))
        nearest=sqrt(fsum((x+ratio*y)**2 for x,y in zip(relative,delta)))
        if nearest<=c.radius:return False
    return True

def face_adjacent(field,a,b):
    x,y=field._cell(a),field._cell(b)
    return sum(abs(i-j) for i,j in zip(x,y))==1

def gap_sites(f,n):
    n.refresh_geometry();out={}
    for a in f.cells:
        if not a.alive:continue
        for b in f.cells:
            if b.id<=a.id or not b.alive:continue
            p=n._patch_between(a,b)
            if p is not None and p not in f.reservoirs:out.setdefault(p,set()).update((a.id,b.id))
    return out

def safe_edges(f,sites):
    field=f.world.resources;points=sorted(sites)
    return [(a,b) for i,a in enumerate(points) for b in points[i+1:] if face_adjacent(field,a,b) and segment_clear(f,a,b)]

class LocalChargeDiffusion:
    def __init__(self,f,n,owner):
        self.f=f;self.comm=n;self.owner=owner;self.last_tick=f.tick
        self.enabled=False;self.records=[];self.last_records=[]
    def step(self):
        f=self.f;n=self.comm
        if getattr(self.owner,'exterior_transport',None) is not self or getattr(self.owner,'_exterior_phase_tick',None)!=f.tick or self.owner.last_tick!=f.tick or getattr(self.owner,'_exterior_integrated_tick',None)!=f.tick:
            raise ValueError('actual native signal phase owns exterior transport')
        if f.tick!=self.last_tick+1 or f.tick!=f.p.developmental_cycle:raise ValueError('one exterior diffusion phase per completed physical tick')
        self.last_tick=f.tick;self.last_records=[]
        if not self.enabled:return []
        sites=gap_sites(f,n);field=f.world.resources
        amount={p:field.available(POS,p,.0001) for p in sites};planned=[]
        for a,b in safe_edges(f,sites):
            source,target=(a,b) if amount[a]>amount[b] else (b,a)
            if n.patches.get(source,f.tick)>=f.tick or amount[source]<=amount[target]:continue
            if n.patches.get(target,-1)>=f.tick:continue
            g=CompartmentGradientSystem()
            g.add_outside(POS,amount[source]);g.add_inside(POS,amount[target]);g.set_permeability(POS,PERMEABILITY)
            observation=g.observe(POS);event=g.transfer(POS,FRACTION)
            assert abs(g.total(POS)-amount[source]-amount[target])<1e-12
            q=event.transferred
            if q>1e-15:planned.append((source,target,q,observation.gradient))
        for source in amount:assert fsum(q for a,b,q,gradient in planned if a==source)<=amount[source]+1e-12
        debited=[]
        for a,b,q,gradient in planned:
            got=field.consume(POS,a,q,radius=.0001,source_id='local exterior diffusion',timestamp=f.tick)
            if abs(got-q)>=1e-12 or not 0<=got<=q+1e-12:raise ValueError('material debit differs from preflight')
            debited.append((a,b,got,gradient))
        for a,b,q,gradient in debited:
            if q<=0:continue
            field.deposit(POS,b,q,source_id='local exterior diffusion',timestamp=f.tick,reason='one clear face gradient step')
            n.patches[b]=f.tick
            row=dict(tick=f.tick,source=a,target=b,amount=q,gradient=gradient,passive_work=0.,source_before=amount[a],target_before=amount[b])
            self.records.append(row);self.last_records.append(row)
        f.audit();return list(self.last_records)

```

## exterior_integrated.py
Source SHA-256: `1f1fc925896e7bccd734f7689b2dd812534e8bb3890e01e9c55f1b09fa92cb32`

```python
from m13_integrated import NativeM13
from local_charge_diffusion import LocalChargeDiffusion
class ExteriorNative(NativeM13):
    def __init__(self,target=16):
        super().__init__(target)
        self.attach_exterior()
    def attach_exterior(self):
        if hasattr(self,'exterior_diffusion'):raise ValueError('exterior already attached')
        self.exterior_diffusion=LocalChargeDiffusion(self.f,self.signals.communication,self.signals)
        self.signals.exterior_transport=self.exterior_diffusion
    def step(self,motion=False,signal=True):
        s=self.signals;f=self.f
        clocks=[s.last_tick,s.history.tick,f.p.developmental_cycle,self.nutrients.last_tick,
                self.oxidant_transport.last_tick,self.digestion.last_tick,self.development.last_tick,
                self.x_development.last_tick,self.charge_development.last_tick,self.exterior_diffusion.last_tick]
        clocks.extend(x.last_tick for x in (self.clearance,self.spent_clearance) if x is not None)
        if (any(t!=f.tick for t in clocks) or not signal or getattr(s,'_exterior_integrated_tick',None) is not None
            or getattr(s,'_exterior_phase_tick',None) is not None
            or s.last_tick!=f.tick or s.history.tick!=f.tick or self.exterior_diffusion.last_tick!=f.tick):
            raise ValueError('exterior requires completed integrated boundary')
        s._exterior_integrated_tick=f.tick+1
        try:
            result=super().step(motion=motion,signal=signal)
            assert self.exterior_diffusion.last_tick==f.tick
            return result
        finally:s._exterior_integrated_tick=None

```

## subset_birth.py
Source SHA-256: `5f842f0d7dbe66f81f722828876e4b002d8717d802ea7bdfeb90ac3e94078a91`

```python
from array import array
from copy import deepcopy
from math import dist
from foundation import SOURCE_RADIUS_CAP
from birth_guard import positive_exterior_samples
from digital_science.compartmentalization import CompartmentSystem

def geometry(points,occupied):
    if len(set(points))!=len(points):return None,[dict(reason='coincident cells')]
    radii=[min(SOURCE_RADIUS_CAP,.45*min((dist(p,q) for j,q in enumerate(points) if i!=j),default=SOURCE_RADIUS_CAP/.45)) for i,p in enumerate(points)]
    blocks=[]
    for pos,materials in sorted(occupied.items()):
        for i,(center,radius) in enumerate(zip(points,radii)):
            d=dist(center,pos)
            if d<=radius or CompartmentSystem._distance(center,pos)<=radius:
                blocks.append(dict(position=pos,materials=materials,projected_cell=i,projected_radius=radius,distance=d))
    for i,p in enumerate(points):
        for j in range(i+1,len(points)):
            if radii[i]+radii[j]>=dist(p,points[j]):blocks.append(dict(reason='overlap',cells=(i,j)))
    return radii,blocks

def select_subset(old_points,candidates,occupied):
    _,blocks=geometry(old_points+[q for _,q in candidates],occupied)
    if not blocks:return list(candidates),[],blocks
    _,old_blocks=geometry(old_points,occupied)
    if old_blocks:return [],[dict(candidate=i,blocking=old_blocks) for i,_ in candidates],blocks
    selected=[];rejected=[]
    for i,q in candidates:
        _,reason=geometry(old_points+[p for _,p in selected]+[q],occupied)
        if reason:rejected.append(dict(candidate=i,position=q,blocking=reason))
        else:selected.append((i,q))
    assert not geometry(old_points+[q for _,q in selected],occupied)[1]
    return selected,rejected,blocks

_FIELDS=('alive','x','y','z','energy','nutrient','damage','age','replication','differentiation','repair','signaling','metabolism','organization','division_progress','state','identity','lineage_id','parent_lineage_id','lineage_depth','birth_cycle')

def guarded_subset_divide(f,dt=1.):
    p=f.p;old=len(f.cells)
    if f.tick != p.developmental_cycle+1 or getattr(f,'_subset_birth_last_tick',None)==f.tick:raise ValueError('subset division only once inside open native physical tick')
    f._subset_birth_last_tick=f.tick
    if p.available_capacity<=0:return p._divide(dt)
    staged=deepcopy(p);born=staged._divide(dt)
    if not born:return p._divide(dt)
    assert p.total_cells==old and all(p.alive[i] for i in range(old)) and not any(p.alive[old:])
    assert p.next_lineage_id==old and all(p.lineage_id[i]==i for i in range(old))
    assert set(k for k,v in vars(p).items() if isinstance(v,(array,bytearray)))==set(_FIELDS)
    old_points=[c.position for c in f.cells]
    proposed=[(i,tuple(float(v[i]) for v in (staged.x,staged.y,staged.z))) for i in range(old,old+born)]
    occupied=positive_exterior_samples(f)
    selected,rejected,blocks=select_subset(old_points,proposed,occupied)
    if not blocks:
        actual=p._divide(dt)
        assert actual==born
        assert [tuple(float(v[i]) for v in (p.x,p.y,p.z)) for i,_ in proposed]==[q for _,q in proposed]
        return actual
    attempted={int(staged.parent_lineage_id[i]) for i,_ in proposed}
    accepted={int(staged.parent_lineage_id[i]) for i,_ in selected}
    assert len(attempted)==len(proposed) and len(accepted)==len(selected)
    for i in range(old):
        p.division_progress[i]=1. if i in attempted and i not in accepted else staged.division_progress[i]
        if i in accepted:
            for name in _FIELDS:getattr(p,name)[i]=getattr(staged,name)[i]
    for new,(src,q) in enumerate(selected,old):
        for name in _FIELDS:getattr(p,name)[new]=getattr(staged,name)[src]
        p.lineage_id[new]=p.next_lineage_id;p.next_lineage_id+=1
        assert tuple(float(v[new]) for v in (p.x,p.y,p.z))==q
    p.total_created+=len(selected);p.total_divisions+=len(selected)
    p.rng.setstate(staged.rng.getstate())
    f.birth_guard_records.append(dict(tick=f.tick,proposed=born,accepted=len(selected),rejected=born-len(selected),blocking_samples=blocks,parents=sorted(attempted),accepted_parents=sorted(accepted),candidate_rejections=rejected,proposed_positions=[q for _,q in proposed]))
    assert p.total_cells==old+len(selected)
    return len(selected)

```

## successor_delta.py
Source SHA-256: `3dcf29036235c831d885fff4ec1fa1097b132966d1e033931059bf83ad687cca`

```python
from pathlib import Path
import gzip,hashlib,json,os,shutil,tempfile,gc
from durable_lazy import (codec_manifest,sha_file,fsync_dir,write,encode_live,reopen_pair,LiveDecoder)
from json_checkpoint import bytes_json,check,source_manifest
from selective_graph import DiskHistory,sha,chain,ZERO
from streaming_checkpoint import MAX_NODES,MAX_RECORD
SCHEMA='unknown-native-successor-delta-v1'
def delta_codec():return codec_manifest()|{'successor_delta.py':sha_file(__file__)}
def read_base(path):
 path=Path(path);h=json.loads((path/'pair.json').read_bytes())
 for n,k in [('history.sqlite','archive_sha256'),('history.manifest.json','archive_manifest_sha256'),('live.json','live_sha256')]:
  if sha_file(path/n)!=h[k]:raise ValueError('base pair hash mismatch '+n)
 if h['source']!=source_manifest() or h['codec']!=codec_manifest():raise ValueError('base codec/source mismatch')
 m=json.loads((path/'history.manifest.json').read_bytes())
 if m['tick']!=h['tick'] or m['audit']!=h['audit'] or m['original_payload_sha256']!=h['original_payload_sha256']:raise ValueError('base manifest mismatch')
 return h,m
def validate_refs(raw,n):
 todo=[json.loads(raw)]
 while todo:
  x=todo.pop()
  if type(x) is list:todo.extend(x)
  elif type(x) is dict:
   if len(x)==1 and 'ref' in x:
    if type(x['ref']) is not int or not 0<=x['ref']<n:raise ValueError('dangling appended reference')
   else:todo.extend(x.values())
def suffix_rows(g,start,end):
 if end['next_node']<start['next_node'] or set(start['streams'])!=set(end['streams']):raise ValueError('new/removed archived stream unsupported')
 n=start['next_node'];head=start['new_node_head']
 for i,b,h in g.db.execute('SELECT node,payload,sha FROM new_nodes WHERE node>=? ORDER BY node',(n,)):
  if i!=n or sha(b)!=h:raise ValueError('bad appended node')
  validate_refs(b,end['next_node']);head=chain(head,i,h);n+=1
  yield ['node',i,b.decode('utf-8'),h]
 if (n,head)!=(end['next_node'],end['new_node_head']):raise ValueError('appended node head mismatch')
 for k in sorted(start['streams'],key=int):
  i=int(k);n,head=start['streams'][k]
  for seq,kind,b,h,c in g.db.execute('SELECT seq,kind,payload,sha,chain FROM records WHERE node=? AND seq>=? ORDER BY seq',(i,n)):
   if seq!=n or kind!='new' or sha(b)!=h or chain(head,seq,h)!=c:raise ValueError('bad appended history row')
   validate_refs(b,end['next_node']);n+=1;head=c
   yield ['row',i,seq,kind,b.decode('utf-8'),h,c]
  if [n,head]!=end['streams'][k]:raise ValueError('appended stream head mismatch')
def gz_write(path,data):
 with open(path,'wb') as f:
  with gzip.GzipFile(fileobj=f,mode='wb',mtime=0) as w:w.write(data)
  f.flush();os.fsync(f.fileno())
def export_delta(f,g,base_path,dest):
 base_path=Path(base_path);dest=Path(dest)
 if dest.exists():raise FileExistsError(dest)
 base,start=read_base(base_path)
 if g.db.in_transaction or g.pending:raise ValueError('finalize physical tick before delta export')
 end=g.verify_manifest(f.tick)
 if end['audit']!=check(f) or f.tick<=start['tick'] or end['original_payload_sha256']!=start['original_payload_sha256']:raise ValueError('wrong successor physical state')
 tmp=Path(tempfile.mkdtemp(prefix=dest.name+'.tmp-',dir=dest.parent));dig=hashlib.sha256();counts={'node':0,'row':0}
 try:
  with (tmp/'records.jsonl.gz').open('wb') as raw:
   with gzip.GzipFile(fileobj=raw,mode='wb',mtime=0) as w:
    for row in suffix_rows(g,start,end):
     b=bytes_json(row)+b'\n';w.write(b);dig.update(b);counts[row[0]]+=1
   raw.flush();os.fsync(raw.fileno())
  live=bytes_json(encode_live(f,g));gz_write(tmp/'live.json.gz',live)
  write(tmp/'successor.manifest.json',bytes_json(end))
  h=dict(schema=SCHEMA,source=source_manifest(),codec=delta_codec(),base_pair_sha256=sha_file(base_path/'pair.json'),base_manifest_sha256=base['archive_manifest_sha256'],base_tick=start['tick'],original_payload_sha256=end['original_payload_sha256'],tick=f.tick,actual=len(f.cells),capacity=f.capacity,audit=f.audit(),counts=counts,records_sha256=dig.hexdigest(),records_gzip_sha256=sha_file(tmp/'records.jsonl.gz'),live_sha256=sha(live),live_gzip_sha256=sha_file(tmp/'live.json.gz'),manifest_sha256=sha_file(tmp/'successor.manifest.json'))
  write(tmp/'delta.json',bytes_json(h));fsync_dir(tmp)
  if dest.exists():raise FileExistsError(dest)
  os.rename(tmp,dest);fsync_dir(dest.parent)
 finally:
  if tmp.exists():shutil.rmtree(tmp)
 return h
MAX_LIVE=512*1024**2
def apply_delta(original,base_path,delta_path,work_archive):
 base_path=Path(base_path);delta_path=Path(delta_path);work_archive=Path(work_archive)
 base,start=read_base(base_path);h=json.loads((delta_path/'delta.json').read_bytes())
 if h['schema']!=SCHEMA or h['source']!=source_manifest() or h['codec']!=delta_codec() or h['base_pair_sha256']!=sha_file(base_path/'pair.json') or h['base_manifest_sha256']!=base['archive_manifest_sha256'] or h['base_tick']!=base['tick'] or h['original_payload_sha256']!=base['original_payload_sha256']:raise ValueError('successor source/base mismatch')
 for name,key in [('records.jsonl.gz','records_gzip_sha256'),('live.json.gz','live_gzip_sha256'),('successor.manifest.json','manifest_sha256')]:
  if sha_file(delta_path/name)!=h[key]:raise ValueError('delta component hash mismatch '+name)
 end=json.loads((delta_path/'successor.manifest.json').read_bytes())
 if end['tick']!=h['tick'] or end['tick']<=start['tick'] or end['audit']!=h['audit'] or end['original_payload_sha256']!=start['original_payload_sha256'] or not start['next_node']<=end['next_node']<=MAX_NODES or set(start['streams'])!=set(end['streams']):raise ValueError('invalid successor manifest')
 with gzip.open(delta_path/'live.json.gz','rb') as r:live=r.read(MAX_LIVE+1)
 if len(live)>MAX_LIVE or sha(live)!=h['live_sha256']:raise ValueError('live hash/bound mismatch')
 old,g,loaded=reopen_pair(original,base_path,work_archive)
 g.live.clear();g.pending.clear();g._fast_seen=None;del old;gc.collect()
 try:
  if loaded!=base:raise ValueError('base manifest changed during open')
  dig=hashlib.sha256();counts={'node':0,'row':0};n=start['next_node'];head=start['new_node_head'];streams={k:list(v) for k,v in start['streams'].items()};last_stream=-1;row_phase=False
  g.db.execute('BEGIN IMMEDIATE')
  with gzip.open(delta_path/'records.jsonl.gz','rb') as r:
   while True:
    raw=r.readline(MAX_RECORD+1)
    if not raw:break
    if len(raw)>MAX_RECORD or not raw.endswith(b'\n'):raise ValueError('invalid delta record bound')
    dig.update(raw);d=json.loads(raw)
    if type(d) is not list or not d:raise ValueError('bad delta record')
    if d[0]=='node' and len(d)==4 and not row_phase:
     _,i,b,q=d;b=b.encode('utf-8')
     if type(i) is not int or i!=n or n>=end['next_node'] or sha(b)!=q:raise ValueError('appended node mismatch')
     validate_refs(b,end['next_node']);g.db.execute('INSERT INTO new_nodes VALUES (?,?,?)',(i,b,q));head=chain(head,i,q);n+=1;counts['node']+=1
    elif d[0]=='row' and len(d)==7:
     row_phase=True;_,i,seq,kind,b,q,c=d;b=b.encode('utf-8');key=str(i)
     if type(i) is not int or i<last_stream or key not in streams:raise ValueError('unknown/out-of-order stream')
     old_n,old_head=streams[key]
     if type(seq) is not int or seq!=old_n or seq>=end['streams'][key][0] or kind!='new' or sha(b)!=q or chain(old_head,seq,q)!=c:raise ValueError('appended stream mismatch')
     validate_refs(b,end['next_node']);g.db.execute('INSERT INTO records VALUES (?,?,?,?,?,?)',(i,seq,kind,b,q,c));streams[key]=[seq+1,c];last_stream=i;counts['row']+=1
    else:raise ValueError('invalid delta record tag/order')
  if dig.hexdigest()!=h['records_sha256'] or counts!=h['counts'] or (n,head)!=(end['next_node'],end['new_node_head']) or streams!=end['streams']:raise ValueError('delta final head/count mismatch')
  for k,(count,c) in streams.items():
   if [count,c]!=start['streams'][k]:g.db.execute('UPDATE streams SET count=?,head=? WHERE node=?',(count,c,int(k)))
  g.db.commit();g.next_id=n;g.committed_next_id=n;g.new_node_head=head
  wm=work_archive.with_suffix('.manifest.json');temp=wm.with_name(wm.name+'.successor-tmp')
  write(temp,bytes_json(end));os.replace(temp,wm);fsync_dir(wm.parent)
  if g.verify_manifest(h['tick'])!=end:raise ValueError('successor full archive verification mismatch')
  d=json.loads(live);dec=LiveDecoder(d['nodes'],g);f=dec.decode(d['root']);aliases={}
  for i,j in d['active_global_aliases'].items():
   if str(int(i))!=i or not 0<=int(i)<g.next_id or type(j) is not int or not 0<=j<len(dec.objects):raise ValueError('invalid successor global alias')
   aliases[int(i)]=dec.objects[j]
  g.live=aliases;g._fast_seen=None
  for v in dec.objects:
   if isinstance(v,DiskHistory) and aliases.get(v.node) is not v:raise ValueError('unresolved successor history identity')
  if (f.tick,len(f.cells),f.capacity,check(f))!=(h['tick'],h['actual'],h['capacity'],h['audit']):raise ValueError('successor live state mismatch')
  return f,g,h
 except Exception:
  g.db.rollback();g.close();raise

```

## cached_history_encoder.py
Source SHA-256: `73eb48474ecd45de21145addce4cf2ced9f1e0b07985389ffa5f263bbe01ebc3`

```python
"""Exact candidate: reuse live/pending identity index within each physical tick.
No change to archive wire format, historical payloads, original graph or ledger.
Use only after comparison against normal selective codec; decoded source body
remains original exact source. Clear cache at finalized/aborted boundaries.
"""
from selective_graph import IndexedGraph,sha
from json_checkpoint import Encoder,bytes_json
class FastIndexedGraph(IndexedGraph):
    def __init__(self,*a,**kw):
        self._fast_seen=None
        super().__init__(*a,**kw)
    def encode_new(self,item):
        g=self
        if g._fast_seen is None:g._fast_seen={id(v):i for i,v in {**g.live,**g.pending}.items()}
        class Nodes:
            def __len__(self):return g.next_id
            def append(self,x):
                if x is not None:raise ValueError('reserve only')
                g.next_id+=1
            def __setitem__(self,i,n):
                b=bytes_json(n);g.db.execute('INSERT INTO new_nodes VALUES (?,?,?)',(i,b,sha(b)))
        class RecordEncoder(Encoder):
            def __init__(self):self.nodes=Nodes();self.seen=g._fast_seen
            def encode(self,x):
                out=super().encode(x)
                if isinstance(out,dict) and 'ref' in out and out['ref']>=len(g.offsets):g.pending[out['ref']]=x
                return out
        return RecordEncoder().encode(item)
    def finalize_tick(self,f):
        try:return super().finalize_tick(f)
        finally:self._fast_seen=None
    def abort_uncommitted_archive_tick(self):
        try:return super().abort_uncommitted_archive_tick()
        finally:self._fast_seen=None

```
