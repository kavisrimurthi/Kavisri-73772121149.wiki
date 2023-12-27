**Q1: Virtualization :**

  1.Download and install Virtual Box  

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/394dda49-093d-46b3-a6ac-a0d99fbd55bf)
 
 2. Download the Ubuntu VM from osboxes.org (https://www.osboxes.org/)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/e030216e-3daf-47ee-b7c3-18b8678292b4)

  3. Import the Ubuntu VM in the virtual box by creating a new VM

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/527d0f1b-0737-4e1a-a6cc-16c57b536bf9)


  **Q2: Git + GitHub** 

  1.Install Git in the Ubuntu VM and take the screenshot of git version that you have installed. 
 
![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/fb3c85e2-98c1-4246-b8bc-504652c1e178)

  2.Create GitHub account with personal mail ID. 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/d646e4fe-c43f-485b-a6e0-7b9abe029c0a)

  3.Create a remote repo in Github account with the name as register_number. 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/c6f93746-63eb-400a-b868-8cedf059f5e6)


  4.Create a file with in the format register_number.txt: 
     a.	Name:
     b.	Department:
     c.	Year:
     d.	Register Number:
     e.	Area of Interest:

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/9b180da0-0909-4a3a-b201-f1b76d66a8a0)


![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/468a695f-b099-4191-821e-ed4ebac0283b)


![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/72b9a616-6cbc-49cf-801d-a53739570c01)


  5.Add the file to the staging area. 

  6.Commit the file to the repo. 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/dc7e0a74-b552-45ff-a649-4d566957ffff)

  7.Push the file to the remote repo. 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/df64bc79-4067-4fed-baf3-de721ea1f9de)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/2c3ec181-7fc8-4e48-8229-c36f7898661d)

**Q3: Jenkins **

  1.Download and install Jenkins in the Ubuntu VM 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/8d8210c2-0405-4853-a4cc-81c9f01c6c06)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/0567512f-2268-4ee7-9a5f-a30618858731)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/d5c665ab-2942-41e7-9e6b-079b4a344c49)

 2.Configure Jenkins with the user name of your register number and take the screenshot of the homepage 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/1ad8b0a0-9e26-4246-b8f8-a9ea73d6dc2f)

 3.Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/de2a758f-d4b6-412a-b8e7-d5b8866d8620)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/b8b0005e-2f88-42aa-9bd3-803dee011941)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/d3923fef-ca81-41a3-8aea-4a12f6d8a4e2)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/999bcd5d-e392-4332-87db-c1f2aa118f2b)

**Q4: Create react app** 

 1.Create a basic react app 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/2d2ec6ae-334f-4759-bed2-0d85fbcbc4e9)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/d3ceaaff-c872-4149-89b6-b72434a50c8d)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/ed01f911-49c0-44fd-909a-8305e2646a23)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/e2071ff7-305b-47f0-8de4-ef74001db978)

 2.Edit the app to display the below mentioned details

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/014fcfab-620e-41a6-8182-c6be68c6ac16)

 3.Test the app locally and take the screenshot 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/55f3ed2f-2e35-45df-9331-27c7afe12c58)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/3557f938-4a49-48c1-ade4-5bbef514960b)
	
 4.Deploy the same app in Github Pages 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/68ead02f-2215-4ef3-97af-5d2a452c103f)


**Q5: Deploy the app in Github Pages via Jenkins** 

 1.Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/da54f078-87cf-41ab-b937-db42386e5dea)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/6e9d3272-f6e5-4d35-acfd-6deabd858988)


 2.Automate the deployment of above created code in this job. The job should be successfully executed 

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/23acf7ca-ad20-4749-9ff2-fed305c36d13)

![image](https://github.com/kavisrimurthi/Kavisri-73772121149/assets/151020665/b7991c21-6b24-49fb-abbc-a0916e99a87d)






