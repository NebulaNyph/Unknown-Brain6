# Atomic digital seed and empty capacity extension

Exact source snapshots from the indicated independent branches. These are complete files, not pseudocode; source provenance and limitations are in DEVELOPMENT_LOG.md.

## `brain6_native_atomic_seed_proof/atomic_seed.py`

SHA-256: `dcbfe0121a427b83a76ba3f9f00954b237e097b2cf6ccc6cbb0592edb8c7c0cf`

```python
"""Original-module digital atom-to-bonded-parcel seed proof.

No real molecular species or biochemical structures are asserted here.
Every atomic mass, position, and energy is a provided normalized input.
The original source detects bonds and connected components. A small
explicit symbolic catalog maps only observed connected compositions
into the separate native Foundation's generic chemical names.

The original BondSystem checks energetic feasibility but does not debit
the atoms on formation. This adapter makes that accounting explicit:
bond energy is removed from available atom stores and recorded once as
bound energy, not converted to usable cellular energy.
"""
from copy import deepcopy
from itertools import combinations
from math import fsum,isfinite
from dataclasses import asdict
from digital_science.substrate.atoms import DigitalAtom,PhysicalMedium
from digital_science.substrate.atoms.bonds import BondSystem
from digital_science.molecular_structure import MolecularStructureSystem
from digital_science.unknown_development.developmental_seed import create_unknown_seed


def founder_pattern():
    # Existing original developmental template, not a new DNA sequence.
    return "|".join(create_unknown_seed().template)


def catalog():
    # Explicit adapter vocabulary. These symbolic pair signatures are
    # not from a periodic table and have no biochemical interpretation.
    pattern=founder_pattern()
    return {("A","B"):"precursor",("B","C"):"fuel",
            ("F","F"):"copy:"+pattern,("A","F"):"substrate:"+pattern}


def _finite(value,label,minimum=0.):
    value=float(value)
    if not isfinite(value) or value<minimum:
        raise ValueError(f"invalid {label}")
    return value


def _pay_bond(a,b,energy):
    # Original bond evaluation authorizes combined available energy.
    # Take half when possible, otherwise redistribute the cost to the
    # other donor. Keep energy in a physically explicit bound account.
    x=min(a.energy,max(energy-b.energy,energy/2.))
    y=min(b.energy,energy-x)
    x+=min(a.energy-x,max(0.,energy-(x+y)))
    paid=x+y
    if abs(paid-energy)>1e-12:
        raise ValueError("Bond expenditure exceeded actual donor energy")
    a.energy-=x;b.energy-=y
    if min(a.energy,b.energy)<0.:
        raise ValueError("Negative atomic energy after payment")
    return paid


def derive_seed(atoms,regions,*,bond_distance=.25):
    """Derive generic finite Foundation parcels from provided digital atoms.

    regions maps every atomic ID to neutral physical source compartments
    'founder' / 'medium'. It does not identify cell types or molecules.
    Components spanning compartments or not recognized by the symbolic
    composition catalog remain fully accounted as unassigned material.
    Input atoms are untouched (disposable copy).
    """
    bond_distance=_finite(bond_distance,"bond distance")
    atoms=list(atoms)
    if len({a.atom_id for a in atoms})!=len(atoms):
        raise ValueError("duplicate atom identity")
    if set(regions)!={a.atom_id for a in atoms} or set(regions.values())-{"founder","medium"}:
        raise ValueError("map each input atom to exactly one source compartment")
    copies={a.atom_id:deepcopy(a) for a in atoms}
    for a in copies.values():
        a.mass=_finite(a.mass,"atom mass")
        a.energy=_finite(a.energy,"atom energy")
        if not all(isfinite(v) for v in (*a.position,a.charge)):
            raise ValueError("invalid atomic spatial/charge state")
    initial_mass=fsum(a.mass for a in copies.values())
    initial_energy=fsum(a.energy for a in copies.values())
    medium=PhysicalMedium()
    bonds=BondSystem(medium,bond_distance=bond_distance)
    paid=[]
    for a,b in combinations(sorted(copies.values(),key=lambda x:x.atom_id),2):
        # Only the original affordability/proximity/affinity mechanism
        # determines whether a bond is available.
        bond=bonds.form(a,b)
        if bond is not None:
            paid.append(_pay_bond(a,b,bond.energy))
    structure=MolecularStructureSystem(copies,bonds)
    components=structure.discover()
    signatures=catalog()
    by_region={"founder":{},"medium":{}}
    details=[]
    unassigned_mass=[];unassigned_energy=[]
    founder_energy=[];fuel_energy=[];other_energy=[]
    active=bonds.active_bonds()
    for component in components:
        ids=component.atom_ids
        signature=tuple(sorted(copies[i].kind for i in ids))
        owners={regions[i] for i in ids}
        count=sum(b.atom_a in ids and b.atom_b in ids for b in active)
        # This adapter recognizes only bonded two-atom symbolic parcels.
        # Neither original atom IDs nor fixture intent select a species.
        name=signatures.get(signature) if len(ids)==2 and count==1 else None
        owner=next(iter(owners)) if len(owners)==1 else None
        energy=fsum(copies[i].energy for i in ids)
        if name is None or owner is None:
            unassigned_mass.append(component.total_mass)
            unassigned_energy.append(energy)
        else:
            target=by_region[owner]
            target[name]=target.get(name,0.)+component.total_mass
            if owner=="founder":
                founder_energy.append(energy)
            elif name=="fuel":
                fuel_energy.append(energy)
            else:
                other_energy.append(energy)
        details.append({"atom_ids":list(ids),"signature":list(signature),
                        "active_bonds":count,"mass":component.total_mass,
                        "remaining_atom_energy":energy,"region":owner,
                        "parcel":name if owner is not None else None})
    bonded=fsum(b.energy for b in active)
    remaining=fsum(a.energy for a in copies.values())
    free_founder=fsum(founder_energy);free_fuel=fsum(fuel_energy)
    residual_other=fsum(other_energy);residual_unassigned=fsum(unassigned_energy)
    unassigned=fsum(unassigned_mass)
    mass_projected=fsum(fsum(v.values()) for v in by_region.values())+unassigned
    energy_projected=fsum((free_founder,free_fuel,residual_other,residual_unassigned,bonded))
    fuel_mass=by_region["medium"].get("fuel",0.)
    audit={"initial_mass":initial_mass,"component_mass":fsum(c.total_mass for c in components),
           "projected_mass":mass_projected,"mass_error":mass_projected-initial_mass,
           "initial_energy":initial_energy,"remaining_atom_energy":remaining,
           "bound_energy":bonded,"bond_payment":fsum(paid),
           "atomic_energy_error":remaining+bonded-initial_energy,
           "projection_energy_error":energy_projected-initial_energy}
    if any(abs(audit[k])>1e-9 for k in
           ("mass_error","atomic_energy_error","projection_energy_error")):
        raise RuntimeError("Atomic seed conservation failed")
    return {"schema":"original-digital-atomic-seed-proof-v1",
            "pattern":founder_pattern(),"founder":by_region["founder"],
            "medium":by_region["medium"],
            # These are explicit normalized adapter projections of
            # remaining energy, not extra material or a second credit
            # added to the still-existing atomic energy inventory.
            "founder_usable_energy":free_founder,
            "medium_fuel_energy":free_fuel,
            "fuel_energy_per_unit":free_fuel/fuel_mass if fuel_mass else None,
            "other_retained_energy":residual_other,
            "unassigned_mass":unassigned,"unassigned_energy":residual_unassigned,
            "bound_energy_retained":bonded,
            "components":details,"atom_states":[a.snapshot() for a in copies.values()],
            "bond_states":[asdict(b) for b in active],
            "physical_medium_events":len(medium.changes),"audit":audit}


def matched_atomic_fixture():
    """Explicit ten-atom, coarse packet fixture for the native proof.

    Atom masses/energy are declared *inputs*, not results. Pair gap .125
    requires the original model's .0125 energy per successful bond. The
    recognized residual energy then supplies the intended native founder
    and fuel chemical-energy input, without a second grant.
    """
    rows=[
        ("q0","A",(0.,0.,0.), +1., .16625,.6,"founder"),
        ("q1","B",(.125,0.,0.),-1.,.16625,.6,"founder"),
        ("q2","F",(2.,0.,0.), +1., .17125,.5,"founder"),
        ("q3","F",(2.125,0.,0.),-1.,.17125,.5,"founder"),
        ("q4","A",(10.,0.,0.),+1.,.00625,1.5,"medium"),
        ("q5","B",(10.125,0.,0.),-1.,.00625,1.5,"medium"),
        ("q6","B",(12.,0.,0.),+1.,4.00625,2.,"medium"),
        ("q7","C",(12.125,0.,0.),-1.,4.00625,2.,"medium"),
        ("q8","A",(14.,0.,0.),+1.,.00625,.5,"medium"),
        ("q9","F",(14.125,0.,0.),-1.,.00625,.5,"medium"),
    ]
    return ([DigitalAtom(i,k,pos,q,energy=e,mass=m) for i,k,pos,q,e,m,_ in rows],
            {i:region for i,_,_,_,_,_,region in rows})


if __name__=="__main__":
    import json
    atoms,regions=matched_atomic_fixture()
    print(json.dumps(derive_seed(atoms,regions),indent=2,allow_nan=False))
```

## `brain6_native_lineage_extension/extension.py`

SHA-256: `7706dffe751cef50a8eedc2b8040c066af04acc031d6e25ad547de19fece0747`

```python
"""Explicit empty capacity extension only, no material or invented cells."""
from array import array
def extend_capacity(f,target,maximum=16384):
    if getattr(f,'in_physical_step',False):raise ValueError('physical tick must be completed')
    if type(target) is not int or not f.capacity<target<=maximum:raise ValueError('capacity must grow within explicit bound')
    old=f.capacity
    p=f.p
    if p is not f.population or p.capacity!=old:raise ValueError('population mismatch')
    before=f.audit()
    old_rng=p.rng.getstate()
    old_ids=tuple(c.id for c in f.cells)
    # All original packed arrays must have exactly capacity entries. Native
    # source's empty defaults are zero except parent_lineage_id=-1.
    fields={k:v for k,v in vars(p).items() if isinstance(v,(array,bytearray))}
    for k,v in fields.items():
        if len(v)!=old:raise ValueError('unexpected native array '+k)
    for k,v in fields.items():
        if isinstance(v,bytearray):v.extend(bytearray(target-old))
        else:v.extend(array(v.typecode,[-1 if k=='parent_lineage_id' else 0])*(target-old))
    p.capacity=f.capacity=target
    assert p.rng.getstate()==old_rng and tuple(c.id for c in f.cells)==old_ids
    assert not any(p.alive[old:])
    assert f.audit()==before
    return dict(tick=f.tick,old_capacity=old,new_capacity=target,actual_cells=len(f.cells),audit=before)
```
