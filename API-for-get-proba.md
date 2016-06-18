After user enter dropdowns and click "Calculate" request on server is needed.

End point : https://herokuapp.com/api/v0/get_proba

GET request is needed.

Data should be in JSON in such way :

In case of speciality way :
> ``{ 'userId'          : str,``

>   ``'subj1'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj2'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj3'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj4'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj5'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj6'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj7'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj8'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj9'           : {name: str, isTested: Boolean, score: num },``
>   ``'subj10'          : {name: str, isTested: Boolean, score: num },``

>   ``'cityName'        : str,``
>   ``'uniName'         : str,``
>   ``'facultatyName'   : str,``
>   ``'specialityName'  : str,``
>   ``'fieldName'       : str }``

In case of field way:
`{ 'userId'          : str,`
  `'cityName'        : str,`
  `'fieldName'       : str,`
  `'subj1'           : {name: str, isTested: Boolean, score: num },`
  `'subj2'           : {name: str, isTested: Boolean, score: num },`
...
  `'subj10'          : {name: str, isTested: Boolean, score: num },``
 }`

Response is : 
`{
'userId' : str, 
'specializations': [ { `
      `'cityName' : str,`
      `'universityName' : str,`
      `'facultatyName': str,`
      `'specialityName': str,`
      `'specProbability' : num (-1, 0, 1, 2)
      }, {...} ...]
}`
