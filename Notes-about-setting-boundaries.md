<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

You can use `ln_tra_dmp` and/or  `ln_dyn3d_dmp` which are adjusted using `rn_time_dmp*` .

You probably won’t need `ln_tra_dmp` as you’re using `cn_tra ='frs'`.

If you use `cn_tra  =  'specified'` then you may need `ln_tra_dmp`.

As you’re using `cn_dyn3d =  'specified'` you may get issues on the boundary if the flows aren’t completely balanced – which is why I use `cn_dyn3d = 'zerograd'` if I run into problems (but you could always try using `ln_dyn3d_dmp`).

With `'specified'` you’re clamping all rim width points equal to the values in the BDY files.
If, when you run, the model crashes because you’re getting fill values from the BDY files, you can turn  `ln_zinterp  = .true.`. This will activate the BDY on-the-fly vertical interpolation and will remove `fill_values` from the arrays