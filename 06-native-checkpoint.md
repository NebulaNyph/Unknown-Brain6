# Inert physical state checkpoint persistence

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_m5_active_persistence/active_checkpoint.py`

SHA-256: `c1c26ed0b49f45bb972c1c744e905fbb7b46d18c734647767f437d05cf5c9e91`

```python
"""Explicit inert JSON checkpoint graph for the frozen active M5 integrated runtime.

No pickle, eval, or arbitrary class lookup from payload. Class identities and
fields are limited to fixed native runtime code selected before parsing save.
Reference nodes preserve authoritative object aliases. Decimal balances stored
as exact strings, packed arrays as numeric items, Random as explicit state.
"""
from pathlib import Path
from decimal import Decimal
from collections import defaultdict
import array,gc,hashlib,importlib,json,math,os,random,sys,tempfile

RUNTIME=Path(__file__).resolve().parent/'runtime'
sys.path.insert(0,str(RUNTIME))
from scale_spatial import SpatialFoundation
from exact_voxel import ExactVoxelResourceField
from m4_integrated import NativeM4Embodied,SwitchableCoupling,SwitchableOutcome
from m5_integrated import NativeM5,IntegratedMotion
from scaled_run import atomic_audit
from group_motion import connected,edges
SCHEMA='unknown-native-m5-active-json-v1'
MAX_BYTES=128*1024**2
# Fixed executable classes from our frozen native source, not derived from save.
TYPE_NAMES={
 'm5_integrated':{'NativeM5','IntegratedMotion'},
 'm4_integrated':{'NativeM4Embodied','SwitchableCoupling','SwitchableOutcome'},
 'scale_spatial':{'SpatialFoundation'},
 'autonomous_signals':{'AutonomousSignals'},
 'tissue_native':{'NativeDifferentiation','_MorphogenReadout'},
 'charge':{'ChargeProcess'},'maintenance':{'LocalMaintenance'},
 'exact_voxel':{'ExactVoxelResourceField'},'spatial_cache':{'CachedCompartmentSystem'},
 'foundation':{'NativeCell'},
 'digital_science.substrate.atoms.medium':{'PhysicalMedium','MediumChange'},
 'digital_science.compartmentalization':{'CompartmentSystem','Compartment'},
 'digital_science.spatial_fields':{'SpatialWorld','SpatialField','ResourceField','ResourceChange'},
 'digital_science.proto_cell':{'ProtoCell'},
 'digital_science.unknown_development.cellular_population':{'CellularPopulation'},
 'digital_science.unknown_development.developmental_genome':{'DevelopmentalRegulator','DevelopmentalGenome','DevelopmentalGene','RegulatoryCondition','RegulatoryState','GeneExpression'},
 'digital_science.unknown_development.cellular_origin':{'CellularOrigin','CellularOriginObservation'},
 'digital_science.unknown_development.developmental_seed':{'DevelopmentalSeed','DevelopmentalObservation'},
 'digital_science.unknown_development.morphogen_field':{'MorphogenField','MorphogenObservation'},
 'digital_science.unknown_development.cellular_communication':{'CellularCommunication','CommunicationSummary'},
 'digital_science.unknown_development.tissue_development':{'TissueDevelopment','TissueObservation'},
 'digital_science.unknown_development.neural_developmental_conditions_163':{'NeuralDevelopmentalConditions','NeuralDevelopmentObservation'},
}
CLASSES={}
for module,names in TYPE_NAMES.items():
    m=importlib.import_module(module)
    for name in names:
        CLASSES[module+'.'+name]=getattr(m,name)
TYPE_KEYS={v:k for k,v in CLASSES.items()}

def bytes_json(v):return json.dumps(v,separators=(',',':'),allow_nan=False).encode()
def digest(v):return hashlib.sha256(v).hexdigest()
def source_manifest():return {'active_checkpoint.py':digest(Path(__file__).read_bytes()), **{p.relative_to(RUNTIME).as_posix():digest(p.read_bytes()) for p in sorted(RUNTIME.rglob('*')) if p.is_file() and p.suffix in ('.py','.json')}}

class Encoder:
    def __init__(self):self.nodes=[];self.seen={}
    def encode(self,x):
        t=type(x)
        if x is None or t in (bool,int,str):return x
        if t is float:
            if math.isnan(x):raise ValueError('NaN float')
            if math.isinf(x):return {'infinity':1 if x>0 else -1}
            return x
        if t is Decimal:
            if not x.is_finite():raise ValueError('non-finite Decimal')
            return {'decimal':str(x)}
        if t is tuple:return {'tuple':[self.encode(y) for y in x]}
        if id(x) in self.seen:return {'ref':self.seen[id(x)]}
        i=len(self.nodes);self.seen[id(x)]=i;self.nodes.append(None)
        if t is list:n=['list',[self.encode(y) for y in x]]
        elif t is dict:n=['dict',[[self.encode(k),self.encode(v)] for k,v in x.items()]]
        elif t is defaultdict:
            if x.default_factory is not list:raise ValueError('unsupported default factory')
            n=['defaultdict_list',[[self.encode(k),self.encode(v)] for k,v in x.items()]]
        elif t is set:n=['set',[self.encode(y) for y in sorted(x)]]
        elif t is bytearray:n=['bytearray',list(x)]
        elif t is array.array:n=['array',x.typecode,list(x)]
        elif t is random.Random:n=['rng',self.encode(x.getstate())]
        elif t in TYPE_KEYS:n=['object',TYPE_KEYS[t],[[k,self.encode(v)] for k,v in vars(x).items()]]
        else:raise ValueError(f'unsupported native state type: {t}')
        self.nodes[i]=n
        return {'ref':i}

class Decoder:
    def __init__(self,nodes):
        if type(nodes) is not list:raise ValueError('nodes list required')
        self.nodes=nodes;self.objects=[]
        for n in nodes:
            k=n[0]
            if k=='list':v=[]
            elif k=='dict':v={}
            elif k=='defaultdict_list':v=defaultdict(list)
            elif k=='set':v=set()
            elif k=='bytearray':v=bytearray(n[1])
            elif k=='array':v=array.array(n[1],n[2])
            elif k=='rng':v=random.Random()
            elif k=='object':
                cls=CLASSES.get(n[1])
                if cls is None:raise ValueError('forbidden class')
                v=object.__new__(cls)
            else:raise ValueError('forbidden node')
            self.objects.append(v)
        # Allocate first, then wire actual graph references; no user code.
        for n,v in zip(nodes,self.objects):
            k=n[0]
            if k=='list':v.extend(self.decode(y) for y in n[1])
            elif k in ('dict','defaultdict_list'):v.update((self.decode(a),self.decode(b)) for a,b in n[1])
            elif k=='set':v.update(self.decode(y) for y in n[1])
            elif k=='rng':v.setstate(self.decode(n[1]))
            elif k=='object':
                names=set()
                for a,b in n[2]:
                    if not isinstance(a,str) or not a.isidentifier() or a.startswith('__') or a in names:raise ValueError('forbidden attribute')
                    names.add(a);object.__setattr__(v,a,self.decode(b))
    def decode(self,x):
        if type(x) in (int,float,str,bool) or x is None:
            if type(x) is float and not math.isfinite(x):raise ValueError('non-finite float')
            return x
        if type(x) is not dict or len(x)!=1:raise ValueError('invalid reference')
        if 'ref' in x:
            i=x['ref']
            if type(i) is not int or not 0<=i<len(self.objects):raise ValueError('invalid node index')
            return self.objects[i]
        if 'infinity' in x and x['infinity'] in (-1,1):return math.copysign(math.inf,x['infinity'])
        if 'tuple' in x:return tuple(self.decode(y) for y in x['tuple'])
        if 'decimal' in x:
            v=Decimal(x['decimal'])
            if not v.is_finite():raise ValueError('non-finite Decimal')
            return v
        raise ValueError('invalid tagged value')

def check(o):
    """Return audits only for a coherent, complete original native M5 tick."""
    if type(o) not in (NativeM5,NativeM4Embodied) or type(o.motion) is not IntegratedMotion:
        raise ValueError('not the frozen integrated M5 body')
    f=o.f; m=o.motion; s=o.signals; d=o.development
    if type(f) is not SpatialFoundation or getattr(f,'in_physical_step',False):
        raise ValueError('wrong physical foundation or incomplete tick')
    if f.p is not f.population or f.charge.f is not f or f.compartments.world is not f.world:
        raise ValueError('foundation reference mismatch')
    if f.origin.cell is not f.cells[0].chemical or type(f.world.resources) is not ExactVoxelResourceField:
        raise ValueError('wrong source cell or field')
    if not (s.f is f and m.f is f and d.f is f and type(s.communication) is SwitchableCoupling
            and s.communication.f is f and type(s.history) is SwitchableOutcome):
        raise ValueError('active-body reference mismatch')
    if not (all(x.population is f.p for x in (d.morphogen,d.communication,d.tissue,d.conditions))
            and d.conditions.morphogen_field.field is d.morphogen):
        raise ValueError('developmental body reference mismatch')
    if not (f.tick==f.p.developmental_cycle==f.world.time==s.last_tick==d.last_tick
            ==s.history.tick==d.morphogen.cycle==d.communication.cycle==d.tissue.cycle==d.conditions.cycle):
        raise ValueError('physical phase clock mismatch')
    if m.last_tick>f.tick or (o.local_records and m.last_tick!=o.local_records[-1]['tick']):
        raise ValueError('motion clock mismatch')
    if len(f.cells)!=len(f.births)+1 or len(f.cells)>f.capacity or f.capacity!=f.p.capacity:
        raise ValueError('lineage count mismatch')
    for i,c in enumerate(f.cells):
        if c.id!=i or (i and not 0<=c.parent_id<i) or (i and int(f.p.parent_lineage_id[i])!=c.parent_id):
            raise ValueError('lineage id mismatch')
        if tuple(float(v[i]) for v in (f.p.x,f.p.y,f.p.z))!=c.position:
            raise ValueError('packed position mismatch')
        if any(not math.isfinite(v) or v<0 for v in (c.energy,*c.inside.values(),*c.chemical.outside.values())) or any(c.chemical.outside.values()):
            raise ValueError('invalid physical inventory')
    if any(v.foundation is not f or v.cell_id!=i for i,v in f.maintenance.items()):
        raise ValueError('maintenance alias mismatch')
    if not f.check_geometry():
        raise ValueError('geometry mismatch')
    positions={c.id:c.position for c in f.cells if c.alive}
    if not connected(positions,edges(positions)):
        raise ValueError('disconnected active group')
    audit=f.audit(); atom=atomic_audit(audit,o.seed)
    if any(not math.isfinite(v) or abs(v)>=1e-9 for k,v in audit.items() if k.endswith('_error')) or any(not math.isfinite(v) or abs(v)>=1e-9 for v in atom.values()):
        raise ValueError('audit mismatch')
    return {'native':audit,'atomic':atom}
def encode_root(o):
    e=Encoder(); root=e.encode(o)
    return dict(root=root,nodes=e.nodes)
def graph_hash(o):
    return digest(bytes_json(encode_root(o)))

def _save(o,path):
    audit=check(o); f=o.f; payload=encode_root(o)
    encoded=bytes_json(payload)
    if len(encoded)>MAX_BYTES:raise ValueError('checkpoint bound exceeded')
    hdr=dict(schema=SCHEMA,source=source_manifest(),run_python=list(sys.version_info[:3]),
        tick=f.tick,capacity=f.capacity,cell_count=len(f.cells),audit=audit,
        payload_sha256=digest(encoded))
    path=Path(path);path.parent.mkdir(parents=True,exist_ok=True)
    fd,tmp=tempfile.mkstemp(prefix=path.name+'.tmp-',dir=path.parent)
    try:
        with os.fdopen(fd,'wb') as w:
            w.write(b'{"header":');w.write(bytes_json(hdr));w.write(b',"payload":');w.write(encoded);w.write(b'}');w.flush();os.fsync(w.fileno())
        os.replace(tmp,path)
    finally:
        if os.path.exists(tmp):os.unlink(tmp)
    return hdr

def _load(path):
    path=Path(path)
    if path.stat().st_size>MAX_BYTES+4*1024**2:raise ValueError('checkpoint bound exceeded')
    with path.open('rb') as r:d=json.load(r)
    h,p=d['header'],d['payload']
    if h['schema']!=SCHEMA or h['source']!=source_manifest():raise ValueError('wrong source/version')
    if digest(bytes_json(p))!=h['payload_sha256']:raise ValueError('corrupt payload')
    dec=Decoder(p['nodes']);o=dec.decode(p['root']);a=check(o);f=o.f
    if (f.tick,f.capacity,len(f.cells),a)!=(h['tick'],h['capacity'],h['cell_count'],h['audit']):raise ValueError('header/state mismatch')
    return o,h

# Large acyclic snapshot construction does not require per-generation GC.
def save(f,path):
    was=gc.isenabled();gc.disable()
    try:return _save(f,path)
    finally:
        if was:gc.enable()

def load(path):
    was=gc.isenabled();gc.disable()
    try:return _load(path)
    finally:
        if was:gc.enable()
```

## `brain6_native_persistence_proof/streaming_checkpoint.py`

SHA-256: `f143577881e4fb341f2315cd5515ea23120d7775787fb5c72cb660494a1ba7b8`

```python
"""Streaming inert JSON Lines graph checkpoints, no history discarded.

Compatible native class/field encoding from v1, but emits each completed
node once instead of retaining duplicate full JSON tree and encoded bytes.
Reader first allocates allowlisted placeholders while verifying SHA, then
rereads exact node records to wire references. File is owner-local only.
"""
import gc,hashlib,json,os,tempfile,math
from pathlib import Path
from json_checkpoint import Encoder,Decoder,CLASSES,TYPE_KEYS,bytes_json,source_manifest,check
from json_checkpoint import Decimal,defaultdict,array,random,sys
SCHEMA='unknown-native-json-lines-graph-v2'
MAX_RECORD=128*1024**2
MAX_NODES=20_000_000
MAX_FILE=8*1024**3

class EmitNodes:
    def __init__(self,w):
        self.w=w;self.count=0;self.written=0;self.hash=hashlib.sha256()
    def __len__(self):return self.count
    def append(self,x):
        if x is not None:raise ValueError('reserve nodes only')
        self.count+=1
        if self.count>MAX_NODES:raise ValueError('node bound')
    def __setitem__(self,i,v):
        raw=bytes_json(['node',i,v])+b'\n'
        if len(raw)>MAX_RECORD:raise ValueError('record bound')
        self.w.write(raw);self.hash.update(raw);self.written+=1

class WriterEncoder(Encoder):
    def __init__(self,w):
        self.seen={};self.nodes=EmitNodes(w)

def save(f,path):
    a=check(f);path=Path(path);path.parent.mkdir(parents=True,exist_ok=True)
    header=dict(schema=SCHEMA,source=source_manifest(),run_python=list(sys.version_info[:3]),
                tick=f.tick,capacity=f.capacity,cell_count=len(f.cells),audit=a)
    fd,tmp=tempfile.mkstemp(prefix=path.name+'.tmp-',dir=path.parent)
    was=gc.isenabled();gc.disable()
    try:
        with os.fdopen(fd,'wb') as w:
            w.write(bytes_json(['header',header])+b'\n')
            enc=WriterEncoder(w);root=enc.encode(f)
            assert enc.nodes.written==enc.nodes.count
            trailer=dict(root=root,node_count=enc.nodes.count,payload_sha256=enc.nodes.hash.hexdigest())
            w.write(bytes_json(['trailer',trailer])+b'\n')
            if w.tell()>MAX_FILE:raise ValueError('file bound')
            w.flush();os.fsync(w.fileno())
        os.replace(tmp,path)
    finally:
        if was:gc.enable()
        if os.path.exists(tmp):os.unlink(tmp)
    return {**header,**trailer}

def allocate(n):
    k=n[0]
    if k=='list':return []
    if k=='dict':return {}
    if k=='defaultdict_list':return defaultdict(list)
    if k=='set':return set()
    if k=='bytearray':return bytearray(n[1])
    if k=='array':return array.array(n[1],n[2])
    if k=='rng':return random.Random()
    if k=='object':
        cls=CLASSES.get(n[1])
        if cls is None:raise ValueError('forbidden class')
        return object.__new__(cls)
    raise ValueError('forbidden node')

def fill(dec,n,v):
    k=n[0]
    if k=='list':v.extend(dec.decode(y) for y in n[1])
    elif k in ('dict','defaultdict_list'):v.update((dec.decode(a),dec.decode(b)) for a,b in n[1])
    elif k=='set':v.update(dec.decode(y) for y in n[1])
    elif k=='rng':v.setstate(dec.decode(n[1]))
    elif k=='object':
        names=set()
        for a,b in n[2]:
            if not isinstance(a,str) or not a.isidentifier() or a.startswith('__') or a in names:raise ValueError('forbidden attribute')
            names.add(a);object.__setattr__(v,a,dec.decode(b))

def read_line(r):
    raw=r.readline(MAX_RECORD+1)
    if not raw:return None,None
    if len(raw)>MAX_RECORD or not raw.endswith(b'\n'):raise ValueError('invalid record length')
    return raw,json.loads(raw)

def scan(path,visit):
    dig=hashlib.sha256();count=0
    with path.open('rb') as r:
        raw,d=read_line(r)
        if not d or d[0]!='header':raise ValueError('missing header')
        h=d[1]
        if h['schema']!=SCHEMA or h['source']!=source_manifest():raise ValueError('wrong source/version')
        while True:
            raw,d=read_line(r)
            if not d:raise ValueError('missing trailer')
            if d[0]=='trailer':
                t=d[1]
                if t['node_count']!=count or t['payload_sha256']!=dig.hexdigest() or r.read(1):raise ValueError('corrupt payload')
                return h,t
            if len(d)!=3 or d[0]!='node' or type(d[1]) is not int or not 0<=d[1]<MAX_NODES:raise ValueError('invalid node record')
            dig.update(raw);count+=1;visit(d[1],d[2])

def load(path):
    path=Path(path)
    if path.stat().st_size>MAX_FILE:raise ValueError('file bound')
    was=gc.isenabled();gc.disable()
    try:
        dec=object.__new__(Decoder);dec.objects=[];missing=object()
        def first(i,n):
            if i>=len(dec.objects):dec.objects.extend([missing]*(i+1-len(dec.objects)))
            if dec.objects[i] is not missing:raise ValueError('duplicate node')
            dec.objects[i]=allocate(n)
        h,t=scan(path,first)
        if len(dec.objects)!=t['node_count'] or any(v is missing for v in dec.objects):raise ValueError('missing node')
        seen=bytearray(len(dec.objects))
        def second(i,n):
            if i>=len(dec.objects) or seen[i]:raise ValueError('duplicate node')
            seen[i]=1;fill(dec,n,dec.objects[i])
        h2,t2=scan(path,second)
        if h2!=h or t2!=t or not all(seen):raise ValueError('checkpoint changed during read')
        f=dec.decode(t['root']);a=check(f)
        if (f.tick,f.capacity,len(f.cells),a)!=(h['tick'],h['capacity'],h['cell_count'],h['audit']):raise ValueError('header/state mismatch')
        return f,{**h,**t}
    finally:
        if was:gc.enable()
```
