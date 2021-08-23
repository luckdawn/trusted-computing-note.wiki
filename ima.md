`imameasurement Imameasurement[]struct{
  imatemplateType string //ima-ng、ima-sig、ima三种
  pcr int
  template struct{
	  algorithm int
	  templateHash string //ima-ng、ima-sig：hash(filedata-hash length, filedata-hash, pathname length, pathname) ima：hash(filedata-hash, filename-hint)
  }
  fileData struct{
	  algorithm int
	  fileDataHash string //hash(filedata)
  }
  fileName string //文件名及路径
  fileSignature string //当imatemplateType配置为'ima-sig'时使用
}
`