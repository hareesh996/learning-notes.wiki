## K-means algorithm

K-means algorithm means repetition of finding the centroid of the cluster and moving the centroid of the cluster. It means there are two steps,
1. Mark the data points that are nearest to centers of the cluster called the centroid (average position of the grouped data)
2. Move the centroid to the average position of the grouped data. 

The below images depict, the initial point of the centroid, and finally reaching the actual center of the grouped data.
1.
![image](https://github.com/hareesh996/learning-notes/assets/10321830/901e3fdb-234c-45fb-bbb7-5e33359419db)

2. 
![image](https://github.com/hareesh996/learning-notes/assets/10321830/528b1a12-3f08-45af-823e-9011065f5db6)

3. The final position of the centroids, by repeating the two steps we will arrive like below
![image](https://github.com/hareesh996/learning-notes/assets/10321830/89371b01-c63d-4872-a82a-cda1f3ad3b5e)

### Algorithm

![image](https://github.com/hareesh996/learning-notes/assets/10321830/ec559219-fe0f-4419-b9a3-2f47096f6daf)

### Optimization

As usual, compared to other algorithms, the cost function is used to determine the right parameters for a centroid. The cost function  for a cluster.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/1729908b-266f-49c1-a437-8a4968c1f589)

