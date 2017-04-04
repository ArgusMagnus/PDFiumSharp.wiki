# PDFium.FPDFImageObj_LoadJpegFile Method 
 

Load an image from a JPEG image file and then set it into *image_object*.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static bool FPDFImageObj_LoadJpegFile(
	FPDF_PAGE[] loadedPages,
	FPDF_PAGEOBJECT image_object,
	Stream stream,
	int count = 0,
	bool inline = true
)
```


#### Parameters
&nbsp;<dl><dt>loadedPages</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a>[]<br />All loaded pages, may be `null`.</dd><dt>image_object</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGEOBJECT">PDFiumSharp.Types.FPDF_PAGEOBJECT</a><br />Handle to an image object.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Stream which provides access to an JPEG image.</dd><dt>count (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to read from *stream* or 0 to read to the end.</dd><dt>inline (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If `true`, this function loads the JPEG image inline, so the image content is copied to the file. This allows *stream* to be closed after this function returns.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` on success.

## Remarks
The image object might already have an associated image, which is shared and cached by the loaded pages. In that case, we need to clear the cached image for all the loaded pages. Pass *loadedPages* to this API to clear the image cache. If the image is not previously shared, `null` is a valid *loadedPages* value.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />