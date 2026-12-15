# Labor types reference

For any labor line, first look up the company's own labor types with `search` (`entityType: "labor_type"`). When using `build_job`, providing `unit_cost` inside the `labor` object works without a `labor_type_id`.

When a system-default trade rate is needed (location-scaled automatically by Bolster when saved), use one of the standard `ac-*` identifiers below. If no specific trade matches, use `ac-3` (general laborer).

## Single-trade labor types (`ac-1` … `ac-25`)

### Brickwork & stonework
| id | trade | typical work |
| --- | --- | --- |
| `ac-1` | 1 bricklayer | bricklaying, brickwork, blockwork |
| `ac-2` | 1 bricklayer's helper | brickwork helper, stonework helper |
| `ac-12` | 1 marble worker | marble work, natural stone work |
| `ac-14` | 1 mosaic & terrazzo worker | mosaic, terrazzo |

### Carpentry & framing
| id | trade | typical work |
| --- | --- | --- |
| `ac-4` | 1 carpenter | carpentry, framing, deck, wood, trim, finish carpentry |

### Concrete
| id | trade | typical work |
| --- | --- | --- |
| `ac-5` | 1 concrete finisher | concrete finishing, slab, footing, foundation |

### Drywall & plaster
| id | trade | typical work |
| --- | --- | --- |
| `ac-6` | 1 drywall hanger | drywall hanging, gypsum board, sheetrock |
| `ac-7` | 1 drywall taper | drywall finishing, tape, mud, joint work |
| `ac-11` | 1 lather | lathing, lath |
| `ac-17` | 1 plasterer | plastering, stucco |
| `ac-18` | 1 plasterer helper | plaster helper |

### Electrical
| id | trade | typical work |
| --- | --- | --- |
| `ac-8` | 1 electrician | electrical, wiring, outlet, switch, lighting, panel, circuit |

### Flooring
| id | trade | typical work |
| --- | --- | --- |
| `ac-9` | 1 floor layer | flooring, hardwood, laminate, vinyl, lvp, tile floor, carpet laying |

### Glass
| id | trade | typical work |
| --- | --- | --- |
| `ac-10` | 1 glazier | glass, glazing, window fitting |

### Industrial & mechanical
| id | trade | typical work |
| --- | --- | --- |
| `ac-13` | 1 millwright | machinery fitting, industrial mechanical work |

### Equipment operators
| id | trade | typical work |
| --- | --- | --- |
| `ac-15` | 1 operating engineer | equipment operation, excavation, skid steer, backhoe |
| `ac-25` | 1 truck driver | trucking, hauling, debris removal |

### Paint
| id | trade | typical work |
| --- | --- | --- |
| `ac-16` | 1 painter | painting, staining, coating |

### Plumbing
| id | trade | typical work |
| --- | --- | --- |
| `ac-19` | 1 plumber | plumbing, supply lines, drains, sinks, toilets, faucets |

### Reinforcing steel
| id | trade | typical work |
| --- | --- | --- |
| `ac-20` | 1 reinforcing iron worker | reinforcing steel, ironwork, structural reinforcement |

### Roofing
| id | trade | typical work |
| --- | --- | --- |
| `ac-21` | 1 roofer | roofing, shingles, underlayment, flashing, gutters |

### HVAC & sheet metal
| id | trade | typical work |
| --- | --- | --- |
| `ac-22` | 1 sheet metal worker | sheet metal, ductwork, HVAC fitting |

### Fire protection
| id | trade | typical work |
| --- | --- | --- |
| `ac-23` | 1 sprinkler fitter | fire sprinklers, fire protection |

### Tile
| id | trade | typical work |
| --- | --- | --- |
| `ac-24` | 1 tile layer | tile laying, tile work, backsplash |

### General labor (default fallback)
| id | trade | typical work |
| --- | --- | --- |
| `ac-3` | 1 laborer | general labor, helper, handyman, demolition, removal, cleanup, prep |

## Crew combinations (`ac-26` … `ac-39`)

Use when a task requires a multi-person crew rather than a single trade.

| id | crew | typical work |
| --- | --- | --- |
| `ac-26` | 1 laborer, 1 carpenter | carpenter crew, framing crew |
| `ac-27` | 1 laborer, 2 carpenters | large framing crew |
| `ac-28` | 2 laborers, 1 carpenter | carpenter with helpers |
| `ac-29` | 1 laborer, 1 operating engineer, 1 reinforcing iron worker | concrete reinforcement crew |
| `ac-30` | 1 laborer, 1 carpenter, 1 concrete finisher, 1 operating engineer, 1 reinforcing iron worker | full concrete and foundation crew |
| `ac-31` | 1 laborer, 1 concrete finisher | concrete and slab crew |
| `ac-32` | 1 laborer, 1 truck driver | haul and disposal crew |
| `ac-33` | 1 laborer, 1 operating engineer | excavation, grading, site prep crew |
| `ac-34` | 1 bricklayer, 1 bricklayer's helper | brickwork crew |
| `ac-35` | 1 drywall hanger, 1 drywall taper | drywall crew |
| `ac-36` | 1 laborer, 1 plumber | plumbing rough-in crew |
| `ac-37` | 1 painter, 1 laborer | painting crew |
| `ac-38` | 1 roofer, 1 laborer | roofing crew |
| `ac-39` | 1 tile layer, 1 laborer | tile and backsplash crew |
