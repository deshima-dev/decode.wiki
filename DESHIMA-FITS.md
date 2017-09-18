**This page and its contents are now moved to the DESHIMA Wiki.**

**Do not edit this page !!**

## Overview

### Essential HDUs

| HDU Name | HDU Type | Description |
| -------- | -------- | ----------- |
| PRIMARY | PrimaryHDU | empty HDU (no meaning) |
| OBSINFO | BinTableHDU | observation information of each spatial pixel |
| READOUT | BinTableHDU | power-converted DESHIMA readout |
| ANTENNA | BinTableHDU | antenna logging with scantype |
| FILTERS | BinTableHDU | filter bandpass characteristics of each KID |
| WEATHER | BinTableHDU | weather information (not used for creating an array?) |

## PRIMARY

### Header

| Keyword | Type | Value | Description |
| ------- | ---- | ----- | ----------- |
| SIMPLE | boolean | T | conforms to FITS standard |
| BITPIX | integer | 8 | array data type |
| NAXIS  | intger | 0 | number of array dimensions |
| EXTEND | boolean | T | - |

### Data

No data.

## OBSINFO

### Header

| Keyword | Type | Value | Description |
| ------- | ---- | ----- | ----------- |
| XTENSION | string | 'BINTABLE' | binary table extension |
| BITPIX | integer | 8 | array data type |
| NAXIS | integer | 2 | number of array dimensions |
| NAXIS1 | integer | - | length of dimension 1 |     
| NAXIS2 | integer | - | length of dimension 2 |
| PCOUNT | integer | 0 | number of group parameters |
| GCOUNT | integer | 1 | number of groups |
| TFIELDS | integer | 8 |number of table fields |
| EXTNAME | string | 'OBSINFO' | name of binary table |      
| FITSTYPE | string | 'DESHIMAFITSv0' | declares DESHIMA FITS |
| TELESCOP | string | - | name of used telescope |
| SITELON | float | - | site longitude in units of deg |
| SITELAT | float | - | site latitude in units of deg |
| DATE-OBS | string | - | YYYY-mm-ddTHH:MM:SS.sss |
| OBSERVER | string | - | name of observer |
| OBJECT | string | - | name of observed object |
| RA | float | - | right ascension of the oeject in units of deg |
| DEC | float | - | declination of the oeject in units of deg |
| EQUINOX | float | - | equinox of coordinates |
| TTYPE1 | string | 'pixelid' | label for field 1 |
| TFORM1 | string | 'K' | data format of field 1 |
| TTYPE2 | string | 'offsetaz' | label for field 2 |
| TFORM2 | string | 'D' | data format of field 2 |
| TUNIT2 | string | 'deg' | data unit of field 2 |
| TTYPE3 | string | 'offsetel' | label for field 3 |
| TFORM3 | string | 'D' | data format of field 3 |
| TUNIT3 | string | 'deg' | data unit of field 3 |
| TTYPE4 | string | 'interval' | label for field 4 |
| TFORM4 | string | 'D' | data format of field 4 |
| TUNIT4 | string | 's' | data unit of field 4 |
| TTYPE5 | string | 'integtime' | label for field 5 |
| TFORM5 | string | 'D' | data format of field 5 |
| TUNIT5 | string | 's' | data unit of field 5 |
| TTYPE6 | string | 'beamsize' | label for field 6 |
| TFORM6 | string | 'D' | data format of field 6 |
| TUNIT6 | string | 'deg' | data unit of field 6 |
| TTYPE7 | string | 'gain' | label for field 7 |
| TFORM7 | string | 'D' | data format of field 7 |
| TUNIT7 | string | '1' | data unit of field 7 |
| TTYPE8 | string | 'kidids' | label for field 8 |
| TFORM8 | string | '[Nkids]K' | data format of field 8 |
| TTYPE9 | string | 'kidfreqs' | label for field 9 |
| TFORM9 | string | '[Nkids]D' | data format of field 9 |

### Data

| Field No. | Field Name | Data Type | Description |
| --------- | ---------- | --------- | ----------- |
| 1 | pixelid | integer | - |
| 2 | offsetaz | float | - |
| 3 | offsetel | float | - |
| 4 | interval | float | - |
| 5 | integtime | float | - |
| 6 | beamsize | float | - |
| 7 | gain | float | - |
| 8 | kidids | integer | - |
| 9 | kidfreqs | float | - |

## READOUT

### Header

| Keyword | Type | Value | Description |
| ------- | ---- | ----- | ----------- |
| XTENSION | string | 'BINTABLE' | binary table extension |
| BITPIX | integer | 8 | array data type |
| NAXIS | integer | 2 | number of array dimensions |
| NAXIS1 | integer | - | length of dimension 1 |
| NAXIS2 | integer | - | length of dimension 2 |
| PCOUNT | integer | 0 | number of group parameters |
| GCOUNT | integer | 1 | number of groups |
| TFIELDS | integer | 4 | number of table fields |
| EXTNAME | string | 'READOUT' | name of binary table |
| FILENAME | string | - | filename?? |
| TTYPE1 | string | 'starttime' | label for field 1 |
| TFORM1 | string | '26A' | data format of field 1 |
| TTYPE2 | string | 'pixelid' | label for field 2 |
| TFORM2 | string | 'K' | data format of field 2 |
| TTYPE3 | string | 'scantype' | label for field 3 |
| TFORM3 | string | '??A' | data format of field 3 |
| TTYPE4 | string | 'arraydata' | label for field 4 |
| TFORM4 | string | '[Nkids]D' | data format of field 4 |

### Data

| Field No. | Field Name | Data Type | Description |
| --------- | ---------- | --------- | ----------- |
| 1 | starttime | string | 'YYYY-mm-ddTHH:MM:SS.ssssss' |
| 2 | pixelid | int | - |
| 3 | scantype | string | - |
| 4 | arraydata | float | - |

## ANTENNA

### Header

| Keyword | Type | Value | Description |
| ------- | ---- | ----- | ----------- |
| XTENSION | string | 'BINTABLE' | binary table extension |
| BITPIX | integer | 8 | array data type |
| NAXIS | integer | 2 | number of array dimensions |
| NAXIS1 | integer | - | length of dimension 1 |
| NAXIS2 | integer | - | length of dimension 2 |
| PCOUNT | integer | 0 | number of group parameters |
| GCOUNT | integer | 1 | number of groups |
| TFIELDS | integer | 3 | number of table fields |
| EXTNAME | string | 'ANTENNA' | name of binary table |
| FILENAME | string | - | filename?? |
| TTYPE1 | string | 'starttime' | label for field 1 |
| TFORM1 | string | '26A' | label for field 1 |
| TTYPE2 | string | 'scantype' | label for field 2 |
| TFORM2 | string | '??A' | data format of field 2 |
| TTYPE3 | string | 'az' | label for field 3 |
| TFORM3 | string | 'D' | data format of field 3 |
| TUNIT3 | string | 'deg' | data unit of field 3 |
| TTYPE4 | string | 'el' | label for field 4 |
| TFORM4 | string | 'D' | data format of field 4 |
| TUNIT4 | string | 'deg' | data unit of field 4 |
| TTYPE5 | string | 'ra' | label for field 5 |
| TFORM5 | string | 'D' | data format of field 5 |
| TUNIT5 | string | 'deg' | data unit of field 5 |
| TTYPE6 | string | 'dec' | label for field 6 |
| TFORM6 | string | 'D' | data format of field 6 |
| TUNIT6 | string | 'deg' | data unit of field 6 |

### Data

| Field No. | Field Name | Data Type | Description |
| --------- | ---------- | --------- | ----------- |
| 1 | starttime | string | 'YYYY-mm-ddTHH:MM:SS.ssssss' |
| 2 | scantype | string | - |
| 3 | az | float | - |
| 4 | el | float | - |
| 5 | ra | float | - |
| 6 | dec | float | - |

## FILTERS

### Header

| Keyword | Type | Value | Description |
| ------- | ---- | ----- | ----------- |
| XTENSION | string | 'BINTABLE' | binary table extension |
| BITPIX | integer | 8 | array data type |
| NAXIS | integer | 2 | number of array dimensions |
| NAXIS1 | integer | - | length of dimension 1 |
| NAXIS2 | integer | - | length of dimension 2 |
| PCOUNT | integer | 0 | number of group parameters |
| GCOUNT | integer | 1 | number of groups |
| TFIELDS | integer | 3 | number of table fields |
| EXTNAME | string | 'FILTERS' | name of binary table |
| FILENAME | string | - | filename?? |
| TTYPE1 | string | 'pixelid' | label for field 1 |
| TFORM1 | string | 'K' | label for field 1 |
| TTYPE2 | string | 'kidid' | label for field 2 |
| TFORM2 | string | 'K' | data format of field 2 |
| TTYPE3 | string | 'bandpass' | label for field 3 |
| TFORM3 | string | '[Nfreq]D' | data format of field 3 |
| TUNIT3 | string | 'a.u.' | data unit of field 3 |
| TTYPE4 | string | 'lorentz' | label for field 4 |
| TFORM4 | string | '4D' | data format of field 4 |
| TUNIT4 | string | 'a.u.' | data unit of field 4 |
| CTYPE3 | string | 'FREQ' | - |
| CRVAL3 | float | 0.0 | - |
| CRPIX3 | float | 0.0 | - |
| CDELT3 | float | - | - |

### Data

| Field No. | Field Name | Data Type | Description |
| --------- | ---------- | --------- | ----------- |
| 1 | pixelid | integer | - |
| 2 | kidid | integer | - |
| 3 | bandpass | float | - |
| 4 | lorentz | float | - |