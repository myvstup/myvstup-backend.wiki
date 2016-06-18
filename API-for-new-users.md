After user insert his zno scores and press button which is defined the way how he would like to receive probs, request on server with zno score should be sent.

End point : https://myvstup.herokuapp.com/api/v0/points

POST request is needed

Data should be in JSON format : {
>   ``'subj1'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj2'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj3'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj4'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj5'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj6'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj7'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj8'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj9'           : {caption: str, isTested: Boolean, score: num },``
>   ``'subj10'          : {caption: str, isTested: Boolean, score: num },``
>   ``'certificateScore': num``


 }

Response looks like { 'userId' : str }