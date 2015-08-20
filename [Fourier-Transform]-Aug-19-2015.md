[](https://www.blogger.com/blogger.g?blogID=193107409678925457)Fourier transform development for nerdamer is going slow.  
 [nerdamer/experimental](https://github.com/brosnanyuen/nerdamer/tree/experimental)  
 So far these tests work:  
![](http://i.imgur.com/iV2phvm.png)
As you can see some of the basic functions work. However, exp,sin,cos are not working. They are harder to implement because I need to factor PI from the inputs. So I modified the core to view PI only as a symbol for now.  
 The other problems I face are euler's identity[Bug #13](https://github.com/jiggzson/nerdamer/issues/13).   
Also any equation of the form (a+bi)^(f(x)) is wrong.  
 I will have to correct JavaScript's infinity to produce the correct behaviour.
-- Brosnan Yuen