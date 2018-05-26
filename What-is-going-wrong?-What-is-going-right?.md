Must look up the original code in Slowmovideo to see how the flow value is handled.

Is it the amount a given pixel in an original image is determined to move to land in its new position in the next frame? If so, creating the intermediate image is not trivial, at least at the compute shader. Well, actually not so trivial, just:

	ix += del * fF.x;
        iy += del * fF.y;

    Result[uint3(ix,iy,0).xy] = _Views2darray.Load(int4(id.x,id.y,_slice,0));

There is no guarantee every ix,iy pixel will be drawn!

Reverse flow might be just grabbed from the next slice:
	ixr += del * fR.x;
	iyr += del * fR.y;

    Result[uint3(ixr,iyr,0).xy] = _Views2darray.Load(int4(id.x,id.y,_slice+1,0));

BUT ixr does not land at ix for a given id.xy. 

Would it be worth it to backsolve the flow, so I get ix,iy and then
  Result[id.xy] = _Views2darray.Load(int4(ix,iy,_slice,0)); 
??

Or, well, it seems this is not a worry. Is not as at first thought. See
https://github.com/slowmoVideo/slowmoVideo/blob/master/src/slowmoVideo/lib/interpolate_sV.cpp
So to get pixel at id.xy, just add flow.xy to that, get the pixel from _Views2darray there.

