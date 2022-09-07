# Faster build after failure

When there is error during build (e.g. checkstyle error), build can be resumed after fixing mistakes, just as maven states itself:
![image](https://user-images.githubusercontent.com/88670521/178671395-8227d229-f4c3-4875-ab4f-adc83ea40ec6.png)


therefore use 
`mvn install -rf :name-of-project-failed` 

# Skip checking of licensing headers
`-Dlicense.skip` 

# Skip checkstyle
`-Dcheckstyle.skip`