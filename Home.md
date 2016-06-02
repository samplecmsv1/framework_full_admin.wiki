```
function get_domain_www($url){
	$host = get_domain($url,true);	
	if(substr_count($host,'.')>1){
		return substr($host,strpos($host,'.')+1);
	}
	return $host;
}
function get_domain($url,$rthost = false){
	$url = strip_tags($url);
	$arr = parse_url($url);
	
	$path = $arr['path'];
	$scheme = $arr['scheme'];
	$host = $arr['host'];
	if(!$arr['scheme']){
		$scheme = 'http';
	}
	if(!$arr['host']){
		if(strpos($path,'/')!==false){
			$host = substr($path,0.,strpos($path,'/'));
		}else{
			$host = $path;
		}
	}
	if($rthost===true){
		return $host;
	}
	
	return $scheme.'://'.$host;
	
}
```