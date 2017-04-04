# PDFium.FPDF_GetNamedDest Method 
 

Get the named destination by index.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static ValueTuple<FPDF_DEST, string> FPDF_GetNamedDest(
	FPDF_DOCUMENT document,
	int index
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to a document.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of a named destination.</dd></dl>

#### Return Value
Type: ValueTuple(<a href="T_PDFiumSharp_Types_FPDF_DEST">FPDF_DEST</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The destination handle and name for a given index, or (<a href="P_PDFiumSharp_Types_FPDF_DEST_Null">Null</a>, `null`) if there is no named destination corresponding to *index*.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />[!:PdfDestinationCollection[int]]<br /><a href="P_PDFiumSharp_PdfDocument_Destinations">PdfDocument.Destinations</a><br />