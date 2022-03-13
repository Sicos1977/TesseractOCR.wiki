# Examples

## Notes
* You need trained data in `tessdata` by language
* You can get them at https://github.com/tesseract-ocr/tessdata or https://github.com/tesseract-ocr/tessdata_fast

## Basic Text from Image from filepath
```cs
using (var engine = new Engine(@"./tessdata", Language.English, EngineMode.Default))
{
    using (var img = TesseractOCR.Pix.Image.LoadFromFile(testImagePath))
    {
        using (var page = engine.Process(img))
        {
            var text = page.Text;
            Console.WriteLine("Mean confidence: {0}", page.MeanConfidence);
            Console.WriteLine("Text (GetText): \r\n{0}", text);
            Console.WriteLine("Text (iterator):");
        }
    }
}
```

## Basic Text from Image bytes
```cs
using (var fs = new FileStream(filename, FileMode.Open, file_access)) ;
using (var ms = new MemoryStream())
{
    fs.CopyTo(ms);
    bytes[] fileBytes = ms.ToArray();
    using (var engine = new Engine(@"./tessdata", Language.English, EngineMode.Default))
    {
        using (var img = TesseractOCR.Pix.Image.LoadFromMemory(fileBytes))
        {
            using (var page = engine.Process(img))
            {
                var txt = page.Text;
            }
        }
    }
}
```

## Image to txt searchable pdf using paths
```cs
using (var renderer = TesseractOCR.Renderers.Result.CreatePdfRenderer(@"test.pdf", @"./tessdata", false))
{
    // PDF Title
    using (renderer.BeginDocument("SearchablePdfTest"))
    {
        const string configurationFilePath = @"C:\tessdata";
        using (var engine = new Engine(configurationFilePath, Language.English, EngineMode.TesseractAndLstm))
        {
            using (var img = TesseractOCR.Pix.Image.LoadFromFile(@"C:\file-page1.jpg"))
            {
                using (var page = engine.Process(img, "SearchablePdfTest"))
                {
                    renderer.AddPage(page);
                }
            }
        }
    }
}
```

## Image to pdf returning file bytes
```cs
var tmpPdfLocation = "./tessdata/pdf";
var sep = Path.PathSeparator;
var tmpFile = tmpPdfLocation + sep + Path.GetTempFileName();
var fileBytes = null;

using (IResultRenderer renderer = Tesseract.PdfResultRenderer.CreatePdfRenderer(tmpFile, @"./tessdata", false))
using (renderer.BeginDocument("Serachablepdftest"))
{
    // string configurationFilePath = @"C:\tessdata";
    using (TesseractEngine engine2 = new TesseractEngine(configurationFilePath, "eng", EngineMode.TesseractAndLstm))
    {
        using (var img = Pix.LoadFromFile(@"C:\file-page1.jpg"))
        {
            using (var page = engine.Process(img, "Searchablepdftest"))
            {
                renderer.AddPage(page);
            }
        }
    }

}
// on dispose file should be created
using(var stream = new FileStream(tmpFile, FileMode.Open, FileAccess.Read))
using(var ms = new MemoryStream())
{
    stream.CopyTo(ms);
    fileBytes = ms.ToArray();
}
// delete tmp file
File.Delete(tmpFile);
```
