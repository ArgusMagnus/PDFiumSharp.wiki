# PDFium.FPDF_GetNamedDestByName Method 
 

Get a the destination handle for the given name.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_DEST FPDF_GetNamedDestByName(
	FPDF_DOCUMENT document,
	string name
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to the loaded document.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of a destination.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_DEST">FPDF_DEST</a><br />The handle to the destination.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />[!:PdfDestinationCollection[string]]<br /><a href="P_PDFiumSharp_PdfDocument_Destinations">PdfDocument.Destinations</a><br />