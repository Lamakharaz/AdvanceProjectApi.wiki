Job Board Platform API:
In this project, we have created a back-end API for the job board platform using framework Node JS and MySQL 
database.
we use Postman to check the app.
Main Features in our project:
Part 1:
* api login admin, We used a method get to get the data 
first step: used the email and password stored in Database
![1](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/ad11f2db-25d9-4415-9d70-9755b03d4b59)
second step : Choose Method get and then put a URL link localhost to login admin http://localhost:8081/LoginAdmin
![2](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/8fb97285-e809-4e7b-9458-d647ee212ddf)
 Print "Login Admin Success" If the email and password are correct
Print "Wrong Email or Password" If one of them not correct

*Read JobList Api:
We stored in the database some jobs that we will display
Stored jobs:
![3](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/452389b4-e628-4a0b-a5dd-ada3b2193866)
display it using method get and URL link localhost http://localhost:8081/LoginAdmin/getJobList
![4](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/2babbfbf-bd51-4ce5-bdf9-419103aeda26)
![5](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/c7fdf51e-d3a5-479a-a766-9e7ce581e778)

*Add joblist Api:
using method post and URL link localhost: http://localhost:8081/LoginAdmin/AddJobList/andriod Devloper/at least 20 year exp/Full Time/2000/Rammallah
![6](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/b3f4bdd7-a3ab-482f-b6e0-db1dec87530a)
appeared in the databases:
![7](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/49ff1b97-6f11-421c-90f5-223415000cb8)

*delete job by id api:
using method delete and URL link localhost :http://localhost:8081/LoginAdmin/deleteJob/8
![8](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/7dfdbfe4-1a16-4d34-8121-a7c74498aa40)
It did not appear, it was deleted
![9](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/a79e762c-522d-4a39-b3ad-301aaf4c8cba)

*Job information update
using method put and URL link localhost :http://localhost:8081/LoginAdmin/UpdateJob/3/QAtesting/at least 10 year exp/Full Time/2500/Ramallah
![10](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/52f9926e-1704-4e3a-a1b9-c734af0d2391)
update happened
![11 (1)](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/a106006b-ac02-4a6e-9f7d-1f51860c22ec)

*Read Request information  Api
using method get and URL link localhost :http://localhost:8081/LoginAdmin/RequestsJobList/
![12](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/a98f229e-b5e8-411b-9eb6-2e9b6848579c)
![13](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/6d05a57d-0c24-4dfc-a785-bbed8c69cb9b)
![14](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/5ec61f00-14a8-4b13-9281-6c7034514d25)

*Get information about job
using method get and URL link localhost :http://localhost:8081/LoginAdmin/getInfoJob/3
![15](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/037e34a2-c0c5-4559-8e11-5b943a0d6602)
![16](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/e1cc91c6-46b4-4474-86c7-ba31350460ef)

*who seeker apply to this job(get information about  who apply(request to this job))
using job id
using method get and URL link localhost :http://localhost:8081/LoginAdmin/getRequesttothisJob/2 
![17](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/696e538d-ac90-4bf7-85a9-5c711647d5de)
![18](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/4119fc7e-6b43-4072-bd55-f2db38668ddd)

*Get information about Seeker
using method get and URL link localhost :http://localhost:8081/LoginAdmin/getInfoseekers/1
![19](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/bcfd0e0f-e1f9-4e2c-be79-e050e07a338d)
![20 (1)](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/3bc0ffa6-cf54-45e5-85a1-55aa927366c3)
![21](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/2af19e22-2093-4cfe-a2a4-064930e11cfc)


*Read Seekers information  Api
using method get and URL link localhost :http://localhost:8081/LoginAdmin/Seekers/
![22](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/011ee4b0-d89d-4c4d-a460-641db600485e)
![23](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/bd95e01f-20f7-4c63-89d7-a6fb45fed308)

Part 2:
*filter by location
using method get and URL link localhost :http://localhost:8081/Seekers/getJobList/FilterByLocation/Nablus
![24](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/c5a14f9d-0071-42b4-adf9-be014b07d7f7)

*Filter by tittle
using method get and URL link localhost :http://localhost:8081/Seekers/getJobList/FilterBytittle/DevOP
![26](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/426b8bd8-6d3f-4c70-9a34-8f124f8f76e7)

*filter by range salary
using method get and URL link localhost :http://localhost:8081/Seekers/getJobList/FilterBySalary/1400/2500
![27](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/b1f46f0f-e7b6-47f0-91ee-5c6b279ab12d)

*Save joblist Api
using method Post and URL link localhost :http://localhost:8081/LoginSeeker/SaveJobList/2
![28](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/92b9878c-6f0a-4a3d-97f3-d355cf626356)
![29](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/41d43f6d-8891-4271-b851-27b028d0bc1a)
![30](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/f5332daf-b8d6-4a24-968c-d093c13fe9b0)

*unsave
using method delete and URL link localhost :http://localhost:8081/LoginSeeker/UnSaveJobList/2
![31](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/8a7c1af0-1730-417f-b0a3-e50d650baf26)
![32](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/e630698c-c832-4bb8-ac1b-b8904de43826)
check it
![33](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/9951220a-9e81-4fe5-ba9c-007acd27a479)

*give all saved jobs  by id_seeker that we was login
using method get and URL link localhost :http://localhost:8081/LoginSeeker/SaveJobList
![34](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/160dffd6-0811-46cd-b544-25cecb6f875f)
![35](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/585b9a6a-b09d-40ab-a635-d1e839ead442)

PART 3
global joblist 
*read JobList by seekers if log or not log Api:
using method get and URL link localhost :http://localhost:8081/Seekers/getJobList
![36](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/a945d301-703d-4d60-bc3f-7dc691b3173e)
![37](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/f63f97ab-a868-4429-a4df-91182115af9b)
![38](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/b6a934a2-6486-4af9-b0f8-5224a77289e4)

Sign up seekers
add seekers api 
using method post and URL link localhost :http://localhost:8081/Seekers/AddSeekers/amjad/amjad@gmail.com/0591234567
![45 (1)](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/5e17d647-f5ee-4f0b-aa8e-c68ea5981829)
![46](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/12ef0a7f-1d98-4251-837e-69a195f87ee2)
![47](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/fc9a3097-d6ae-43bc-a62c-65d99a499c13)


*Login Seeker
using method get and URL link localhost :http://localhost:8081/LoginSeeker
![39](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/77983132-a49d-4c6f-8803-64d151c6bb88)

*upload Cv for Seeker
![40](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/bcf56b81-a4ee-4b1f-895c-c2b1b83138a0)
using method post and URL link localhost :http://localhost:8081/LoginSeeker/uploadCv/5
![41](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/4a268bb3-b045-4e1b-a334-78bbf501ba7d)
![42](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/5844d31d-79de-4269-acfa-0bae44fc1f81)
![43](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/e346ded7-67a5-4316-82ae-63c88ec95474)
![44](https://github.com/Lamakharaz/AdvanceProjectApi/assets/94807919/318b8c58-ab09-4e04-bed5-c2c8ec09adc6)
































