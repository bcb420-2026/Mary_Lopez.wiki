Welcome to the Mary_Lopez wiki!  
 here I will document my journey of bioinformatics week by week   

# week 1
I downloaded docker off the website: https://www.docker.com/products/docker-desktop/  
I set my desired working directory  
I ran the commands in the terminal:   
`docker run -e PASSWORD=changeit  
-v "$(pwd)":/home/rstudio/projects  
-p 8787:8787   
risserlin/bcb420-base-image:winter2024-arm64`   
I ran into an error as I needed to add a \ to the end of each line    
then I was able to download it smoothly, I ran the image by pressing the play button and accessed r studio by localhost :8787 

# week 3
I am finding it hard to document my progress as I am learning so much so fast   
here is a link to my GeometaDB tutorial exercises: https://github.com/bcb420-2026/Mary_Lopez/blob/main/in_class_exercises/using_geometadb/06-exercises.Rmd.   
here I was able to render it 
http://localhost:8787/files/projects/in_class_exercises/using_geometadb/docs/exercises-inspect-specific-geo-series.html

Don’t forget
 bookdown::render_book(".")

