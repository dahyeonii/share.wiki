/// <summary>
/// 파일 압축 해제하기
/// </summary>
/// <param name="sourceFilePath">소스 파일 경로</param>
/// <param name="targetDirectoryPath">타겟 디렉토리 경로</param>
public void DecompressFile(string sourceFilePath, string targetDirectoryPath)
{
    DirectoryInfo targetDirectoryInfo = new DirectoryInfo(targetDirectoryPath);
 
    if(!targetDirectoryInfo.Exists)
    {
        targetDirectoryInfo.Create();
    }
 
    FileStream sourceFileStream = new FileStream(sourceFilePath, FileMode.Open);
 
    ZipInputStream zipInputStream = new ZipInputStream(sourceFileStream);
 
    byte[] bufferByteArray = new byte[2048];
 
    while(true)
    {
        ZipEntry zipEntry = zipInputStream.GetNextEntry();
 
        if(zipEntry == null)
        {
            break;
        }
 
        if(zipEntry.Name.LastIndexOf('\\') > 0)
        {
            string subdirectory = zipEntry.Name.Substring(0, zipEntry.Name.LastIndexOf('\\'));
 
            if(!Directory.Exists(Path.Combine(targetDirectoryInfo.FullName, subdirectory)))
            {
                targetDirectoryInfo.CreateSubdirectory(subdirectory);
            }
        }
 
        FileInfo targetFileInfo = new FileInfo(Path.Combine(targetDirectoryInfo.FullName, zipEntry.Name));
 
        using(FileStream targetFileStream = targetFileInfo.Create())
        {
            while(true)
            {
                int readCount = zipInputStream.Read(bufferByteArray, 0, bufferByteArray.Length);
 
                if(readCount == 0)
                {
                    break;
                }
 
                targetFileStream.Write(bufferByteArray, 0, readCount);
            }
        }
    }
 
    zipInputStream.Close();
}


출처: http://icodebroker.tistory.com/1614 [ICODEBROKER]
