
Rest Template
-------------
Rest Template is used to call a service from anther service ,it contains default http methods implementation GET,PUT,POST,DELETE . 

RestTemplate has method calls getForEntity,exchange to do get and post requests

restTemplate.exchange(URI,httpmethod(get/post,httpEntity,class)
restTemplate.getForEntity (url,class,map of input variables)

ResponseEntity<.> responseEntity =
		        restTemplate.getForEntity (url,calss,maURI variables)
				
			<Bean...> class = responseEntity.getBody();