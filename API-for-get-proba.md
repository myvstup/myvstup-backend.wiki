After user enter dropdowns and click "Calculate" request on server is needed.

End point : https://herokuapp.com/api/v0/get_proba

GET request is needed.

Data should be in JSON in such way :

In case of specialty way :
`{ 'userId'          : str,`
  `'cityName'        : str,`
  `'uniName'         : str,`
  `'facultatyName'   : str,`
  `'specialityName'  : str,`
  `'fieldName'       : str }`

In case of field way:
`{ 'userId'          : str,`
  `'cityName'        : str,`
  `'fieldName'       : str }`

Response is : 
`[ { 'userId' : str,`
    `'cityName' : str,`
    `'universityName' : str,`
    `'facultatyName': str,`
    `'specialityName': str,`
    `'spec_score' : 'failScore' or 'uncertaintyScore' or 'middleScore' or 'succeedScore'}, ... ]`
