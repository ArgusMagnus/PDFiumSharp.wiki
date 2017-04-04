# PDFium.FPDFAction_GetFilePath Method 
 

Gets the file path of a <a href="T_PDFiumSharp_Types_FPDF_ACTION">FPDF_ACTION</a> of type <a href="T_PDFiumSharp_ActionTypes">RemoteGoTo</a> or <a href="T_PDFiumSharp_ActionTypes">Launch</a>.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string FPDFAction_GetFilePath(
	FPDF_ACTION action
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_ACTION">PDFiumSharp.Types.FPDF_ACTION</a><br />Handle to the action. Must be of type <a href="T_PDFiumSharp_ActionTypes">RemoteGoTo</a> or <a href="T_PDFiumSharp_ActionTypes">Launch</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The file path of *action*.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="P_PDFiumSharp_PdfAction_FilePath">PdfAction.FilePath</a><br />