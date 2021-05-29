# SetJob (Sent a letter)
> To be able to send a letter, you need to upload a ready printable PDF. Please keep in mind the correct spacing!  
> Please note the [terms and conditions](https://www.letterxpress.de/account/api) of LetterXpress.de.

**Params:** 
| Type      | Name         | Description                                                                    |
|-----------|--------------|--------------------------------------------------------------------------------|
| string    | address      | Any, read (it tries to read the address automatically within the window area). |
| FileInfo  | pdfFilePath  | The path to the local PDF file.                                                |
| DateTime  | dispatchDate | Date when the letter should be sent.                                           |
| bool      | c4           | Shipping optional in C4 envelope, automatic from 9 sheets onwards.             |
| bool      | color        | Color printing or black and white.                                             |
| PrintMode | printMode    | Simplex or Duplex.                                                             |
| Shipment  | shipment     | National (Germany) or International.                                           |

**Example:**
```cs
await library.Job.SetJob(
    "Der Straßenname, 1A, 38100 Braunschweig",
    new FileInfo("C:\\brieflayout.pdf"),
    DateTime.Now.AddDays(1),
    false,
    false,
    PrintMode.SIMPLEX,
    Shipment.NATIONAL_GERMANY
);
```

