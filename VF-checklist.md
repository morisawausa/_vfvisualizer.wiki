# VF checklist
General steps and documentation for preparing a variable font from Glyphs App

### 1. Within Glyphs App
- [ ] Axis order should be Optical Size → Width → Weight → Italic (if in the same file)
- [ ] Rename to [Fontname] VF
- [ ] Remove non-exporting glyphs
- [ ] Remove anchors from spacing diacritics
- [ ] Remove glyphs that do not have a unicode and are not accessible via any OpenType feature (i.e. `Esacute-cy`, `Zeacute-cy` upper and lower case) or add a Stylistic Set to make them accessible

### 2. Substitutions
If needed, follow the steps at [VFVisualizer](https://github.com/morisawausa/_vfvisualizer) to setup substitution rules and update your design space file.

### 3. Conversions via Terminal
- [ ] Convert to Production names upon export
```console
fontmake -m DesignspaceFile.designspace -o variable --production-names
```

- [ ] Convert to `.ttx` format to manually edit the tables of resulting file
```console
ttx fontname-vf.ttf
```

### 4. TTX / Text Editor
- [ ] `<STAT>` table: add an `<AxisValueArray>` in the STAT table (See note. 1)
- [ ] `<avar>` table: verify the axis mappings
- [ ] `<fvar>` table: Rounded Named Instance axis values to integers
- [ ] `<FeatureRecord>` table: Add a `<FeatureParamsStylisticSet>` tag to tie the `ss` tags to their names  (See note 2.)
- [ ] `<namerecord>` table: Add name record tags for Stylistic Set names and key Axis names  (See note 3.)


##  1. Axis Values Array table
The `AxisValueArray` table sets up a default value, as well as a range, for areas of the design space . Whereas Named Instances define specific coordinates for all axes, these records setup values within each axis independently; i.e. a value for `Compressed`, `Light`, etc. Read more at on the STAT table at [Samsa](https://www.axis-praxis.org/samsa/)

These names need to be defined in the `namerecord` table, associated via the `<ValueNameID>` tag. It’s useful to enter the name in the comments `<!-- -->` for easy reference. *Elidable* names, marked with `<Flags value="2"/>` can be omitted when constructing names (i.e. the "Normal" width)

Sample from Magmatic:
```xml
<AxisValueArray>
  <AxisValue index="0" Format="2">
    <AxisIndex value="0"/>
    <Flags value="0"/>
    <ValueNameID value="401"/> <!-- Compressed -->
    <NominalValue value="50.0"/>
    <RangeMinValue value="50.0"/>
    <RangeMaxValue value="70.0"/>
  </AxisValue>
  <AxisValue index="0" Format="2">
    <AxisIndex value="0"/>
    <Flags value="0"/>
    <ValueNameID value="402"/> <!-- Condensed -->
    <NominalValue value="77.0"/>
    <RangeMinValue value="70.0"/>
    <RangeMaxValue value="90.0"/>
  </AxisValue>
  <AxisValue index="0" Format="2">
    <AxisIndex value="0"/>
    <Flags value="2"/>  <!-- ElidableAxisValueName -->
    <ValueNameID value="403"/> <!-- Normal -->
    <NominalValue value="100.0"/>
    <RangeMinValue value="90.0"/>
    <RangeMaxValue value="110.0"/>
  </AxisValue>
  .
  .
  .
  <AxisValue index="0" Format="2">
    <AxisIndex value="1"/>
    <Flags value="0"/>
    <ValueNameID value="271"/> <!-- Thin -->
    <NominalValue value="100.0"/>
    <RangeMinValue value="100.0"/>
    <RangeMaxValue value="150.0"/>
  </AxisValue>
  <AxisValue index="1" Format="2">
    <AxisIndex value="1"/>
    <Flags value="0"/>
    <ValueNameID value="272"/> <!-- Extralight -->
    <NominalValue value="200.0"/>
    <RangeMinValue value="150.0"/>
    <RangeMaxValue value="250.0"/>
  </AxisValue>
  .
  .
  .
```

## 2. Feature Records
When using `fontmake`, feature names for stylistic sets need to be manually set up via a `FeatureParamsStylisticSet` tag that links a `UINameID` to a `namerecord.`
It’s useful to enter the name in the comments `<!-- -->` for easy reference.

**Sample Feature Record**
```xml
<FeatureRecord index="27">
  <FeatureTag value="ss08"/>
  <Feature>
    <FeatureParamsStylisticSet>
      <Version value="0"/>
      <UINameID value="307"/>  <!--ss08 Macedonian Cyrillic -->
    </FeatureParamsStylisticSet>
    <!-- LookupCount=1 -->
    <LookupListIndex index="0" value="10"/>
  </Feature>
</FeatureRecord>
```

## Name Records
The name record table contains the names of all the axes / instances / features associated in other areas of the file. They are linked up via `nameID` value.

**Sample Name Record**
```xml
<namerecord nameID="307" platformID="3" platEncID="1" langID="0x409">
    Macedonian Cyrillic
</namerecord>
.
.
.
<namerecord nameID="401" platformID="1" platEncID="0" langID="0x0" unicode="True">
    Compressed
</namerecord>
<namerecord nameID="402" platformID="1" platEncID="0" langID="0x0" unicode="True">
    Condensed
</namerecord>
<namerecord nameID="403" platformID="1" platEncID="0" langID="0x0" unicode="True">
    Normal
</namerecord>
```

**General note:** I’ve found it useful to save all of the tables above as a separate `xml` file for easy reference when generating variable fonts — that way you can copy and paste them back in as needed.