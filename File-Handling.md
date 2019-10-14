NativeFileHandler Android  

  public class NativeFileHandler : INativeFileHandler
    {
        public string path { get; set; }
        public NativeFileHandler()
        {
            path = Xamarin.Essentials.FileSystem.AppDataDirectory;

#if DEBUG
#endif
            path = Android.OS.Environment.ExternalStorageDirectory.AbsolutePath+"/Desiclipz";

            CreateFolder();

        }
        public bool SaveFile(string filename, byte[] fileData)
        {
            try
            {
                //string directoryName = Path.GetDirectoryName(fileNameAndPath);
                //string filename = Path.GetFileName(fileNameAndPath);
                //  var   directoryName = Path.Combine(_path, filename);

                CreateFolder(path);
                var dir = new Java.IO.File(path);
                string filePath = System.IO.Path.Combine(dir.Path, filename);
                File.WriteAllBytes(filePath, fileData);
                return true;
            }
            catch (System.Exception e)
            {
                return false;
            }
        }

        public byte[] GetFile(string filename)
        {
            try
            {
                var filePath = Path.Combine(path, filename);
                var bytes = File.ReadAllBytes(filePath);
                return bytes;
            }
            catch (Exception ex)
            {
                return new byte[1];
            }
        }

        public byte[] GetFileByFilePath(string filePath)
        {
            try
            {
               // var filePath = Path.Combine(_path, filename);
                var bytes = File.ReadAllBytes(filePath);
                return bytes;
            }
            catch (Exception ex)
            {
                return new byte[1];
            }
        }


        public void CreateFolder(string filepath = "")
        {
            Java.IO.File dir;
            if (!String.IsNullOrEmpty(filepath))
            {
                dir = new Java.IO.File(filepath);
            }
            else
            {
                dir = new Java.IO.File(path);
            }

            if (!dir.Exists())
                dir.Mkdirs();
        }

        public void DeleteFile(string filepath)
        {
            Java.IO.File dir;
            dir = new Java.IO.File(filepath);

            if (dir.Exists())
                dir.Delete();
        }

        public void DeleteAllFiles()
        {
            Java.IO.File dir;
            dir = new Java.IO.File(path);
            var files = dir.ListFiles();
            foreach (var item in files)
            {
                DeleteFile(item.AbsolutePath);
            }

           
        }

    }


ios

    public class NativeFileHandler : INativeFileHandler
    {
        public string path { get; set; }

        public NativeFileHandler()
        {

          //  path = Xamarin.Essentials.FileSystem.AppDataDirectory;

            path = Path.GetTempPath()+ "/Documents";

            CreateFolder(path);
        }


        public bool SaveFile(string filename, byte[] data)
        {
            try
            {
                //string directoryName = Path.GetDirectoryName(fileNameAndPath);
                //string filename = Path.GetFileName(fileNameAndPath);
                //var  directoryName = Path.Combine(_path, filename);

                Directory.CreateDirectory(path);
                var filePath = Path.Combine(path, filename);
                File.WriteAllBytes(filePath, data);
                return true;
            }
            catch (Exception e)
            {
                return false;
            }

        }

        public byte[] GetFile(string filename)
        {
            try
            {
                var filePath = Path.Combine(path, filename);
                var bytes = File.ReadAllBytes(filePath);
                return bytes;
            }
            catch (Exception ex)
            {
                return new byte[1];
            }

        }

        public byte[] GetFileByFilePath(string filePath)
        {
            try
            {
                var bytes = File.ReadAllBytes(filePath);
                return bytes;
            }
            catch (Exception ex)
            {
                return new byte[1];
            }
        }

        public void CreateFolder(string filepath = "")
        {
            if (!String.IsNullOrEmpty(filepath))
            {
                Directory.CreateDirectory(filepath);

            }
            else
            {
                Directory.CreateDirectory(path);
            }
        }

        public void DeleteFile(string filepath)
        {
            File.Delete(filepath);
        }

        public void DeleteAllFiles()
        {
            //File dir = new System.IO.File(path);
            //var files = dir.ListFiles();
            //foreach (var item in files)
            //{
            //    DeleteFile(item.AbsolutePath);
            //}
        }
    }

