[](https://www.blogger.com/blogger.g?blogID=193107409678925457)Fourier transform development for nerdamer is going slow.  
 [nerdamer/experimental](https://github.com/brosnanyuen/nerdamer/tree/experimental)  
 So far these tests work:  
![](https://lh3.googleusercontent.com/mIgW9fGJlvI3j8VIPAHDa88Cx2dWaquKGvxBQS3_fjvHypf1lW5wsOt3Km2AmXe44gPNd8o9KeQhqzQ=w1572-h834)
As you can see some of the basic functions work. However, exp,sin,cos are not working. They are harder to implement because I need to factor PI from the inputs. So I modified the core to view PI only as a symbol for now.  
 The other problems I face are euler's identity[Bug #13](https://github.com/jiggzson/nerdamer/issues/13).   
Also any equation of the form (a+bi)^(f(x)) is wrong.  
 I will have to correct JavaScript's infinity to produce the correct behaviour.
-- Brosnan Yuen