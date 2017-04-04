# PDFium.FPDFAction_GetURIPath Method 
 

Gets URI path of a <a href="T_PDFiumSharp_Types_FPDF_ACTION">FPDF_ACTION</a> of type <a href="T_PDFiumSharp_ActionTypes">Uri</a>.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string FPDFAction_GetURIPath(
	FPDF_DOCUMENT document,
	FPDF_ACTION action
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to the document.</dd><dt>action</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_ACTION">PDFiumSharp.Types.FPDF_ACTION</a><br />Handle to the action. Must be of type <a href="T_PDFiumSharp_ActionTypes">Uri</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The URI path of *action*.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="P_PDFiumSharp_PdfAction_Uri">PdfAction.Uri</a><br />