# PDFium.FPDFText_LoadFont Method 
 

Returns a font object loaded from a stream of data. The font is loaded into the document. The caller does not need to free the returned object.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_FONT FPDFText_LoadFont(
	FPDF_DOCUMENT document,
	FontTypes font_type,
	bool cid,
	byte[] data,
	int index = -1,
	int count = 0
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to the document.</dd><dt>font_type</dt><dd>Type: <a href="T_PDFiumSharp_FontTypes">PDFiumSharp.FontTypes</a><br />\[Missing <param name="font_type"/> documentation for "M:PDFiumSharp.PDFium.FPDFText_LoadFont(PDFiumSharp.Types.FPDF_DOCUMENT,PDFiumSharp.FontTypes,System.Boolean,System.Byte[],System.Int32,System.Int32)"\]</dd><dt>cid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A value specifying if the font is a CID font or not.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The data, which will be copied by the font object.</dd><dt>index (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first byte to be copied from *data*.</dd><dt>count (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to copy from *data* or a negative value to copy all bytes.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_FONT">FPDF_FONT</a><br />Returns NULL on failure.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />