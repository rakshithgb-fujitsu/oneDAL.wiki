After multiple efforts from collaborators, oneDAL now supports a reference implementation with OpenBLAS backend on multiple platforms (x86, aarch64 & risc). There is still some work pending to have a production grade oneDAL ready, listing out these tasks to start a thread on ownership by the community. 

<h3>Math Function (service_math_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
  </tr>
  <tr>
    <td rowspan="4">Not Implemented</td>
    <td>sErfInv</td>
  </tr>
  <tr>
    <td>sCdfNormInv</td>
  </tr>
  <tr>
    <td>vErfInv</td>
  </tr>
  <tr>
    <td>vCdfNormInv</td>
  </tr>
  <tr>
    <td rowspan="8">SIMD/Vectorizations/Optimization Pending</td>
    <td>vPowx</td>
  </tr>
  <tr>
    <td>vErf</td>
  </tr>
  <tr>
    <td>vExp</td>
  </tr>
  <tr>
    <td>vTanh</td>
  </tr>
  <tr>
    <td>vSqrt</td>
  </tr>
  <tr>
    <td>vLog</td>
  </tr>
  <tr>
    <td>vLog1p</td>
  </tr>
  <tr>
    <td>vCeil</td>
  </tr>
</table>

<h3>RNG (service_rng_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
  </tr>
  <tr>
    <td>Not Implemented</td>
    <td>RNG Leapfrog Stream</td>
  </tr>
  <tr>
    <td>Optimizations</td>
    <td>Arm released a new armpl with OpenRNG based on MKL RNG. This integration would bring bitwise accuracy with MKL counterpart. I'm not sure how RISC can take advantage of this.</td>
  </tr>
</table>

<h3>Utilities (service_service_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
  </tr>
  <tr>
    <td rowspan="4">Not Implemented</td>
    <td>serv_get_ht()</td>
  </tr>
  <tr>
    <td>serv_get_ncpus()</td>
  </tr>
  <tr>
    <td>serv_get_ncorespercpu()</td>
  </tr>
  <tr>
    <td>serv_set_memory_limit()</td>
  </tr>
  <tr>
    <td rowspan="8">Optimizations</td>
    <td>serv_memcpy_s()</td>
  </tr>
  <tr>
    <td>serv_memmove_s()</td>
  </tr>
  <tr>
    <td>serv_strncpy_s()</td>
  </tr>
  <tr>
    <td>serv_strncat_s()</td>
  </tr>
  <tr>
    <td>serv_string_to_double()</td>
  </tr>
  <tr>
    <td>serv_string_to_int()</td>
  </tr>
  <tr>
    <td>serv_int_to_string()</td>
  </tr>
  <tr>
    <td>serv_double_to_string()</td>
  </tr>
</table>

<h3>SPBLAS (service_spblas_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
    <th>Ownership</th>
  </tr>
  <tr>
    <td rowspan="2">Not Implemented</td>
    <td>xcsrmultd</td>
    <td>Fujitsu</td>
  </tr>
  <tr>
    <td>csrmv</td>
    <td>Fujitsu</td>
  </tr>
  <tr>
    <td>SIMD/Optimizations/Vectorizations</td>
    <td>All kernels in this file, as a first step we can write optimized base implementation and then focus on platform specific tuning.</td>
    <td></td>
  </tr>
</table>

<h3>VSL (service_stat_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
  </tr>
  <tr>
    <td rowspan="9">Not Implemented</td>
    <td>xcp</td>
  </tr>
  <tr>
    <td>xxcp_weight</td>
  </tr>
  <tr>
    <td>xxvar_weight</td>
  </tr>
  <tr>
    <td>x2c_mom</td>
  </tr>
  <tr>
    <td>xoutlierdetection</td>
  </tr>
  <tr>
    <td>xLowOrderMoments</td>
  </tr>
  <tr>
    <td>xSumAndVariance</td>
  </tr>
  <tr>
    <td>xQuantiles</td>
  </tr>
  <tr>
    <td>xSort</td>
  </tr>
  <tr>
    <td>SIMD/Optimizations/Vectorizations</td>
    <td>All kernels in this file, as a first step we can write optimized base implementation and then focus on platform specific tuning.</td>
  </tr>
</table>

<h3>Threading Utilities (service_stat_ref.h):</h3>
<table>
  <tr>
    <th>Status</th>
    <th>Function</th>
  </tr>
  <tr>
    <td rowspan="7">Not Implemented</td>
    <td>_daal_mkl_threader_for()</td>
  </tr>
  <tr>
    <td>_daal_mkl_threader_for_ordered()</td>
  </tr>
  <tr>
    <td>_daal_mkl_threader_sections()</td>
  </tr>
  <tr>
    <td>_daal_mkl_threader_ordered()</td>
  </tr>
</table>

<h3>Other Tasks</h3>
<table>
  <tr>
    <th>Task</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Block size optimization</td>
    <td>Come up with a new interface to make it platform agnostic.</td>
  </tr>
  <tr>
    <td>Platform specific optimizations</td>
    <td>Many algorithms have platform specific chunks like if AVX512, move this code to a new interface to make it platform agnostic.</td>
  </tr>
  <tr>
    <td>Unification of reference and mkl files</td>
    <td>To support any backend in the future beyond MKL and OpenBLAS, design a new structure i.e. either opt for oneMKL interfaces or a more oneDAL specific approach (this would be better given oneDAL needs more than what oneMKL can offer).</td>
  </tr>
  <tr>
    <td>Bazel Build System</td>
    <td>Complete the port of build system from Make to Bazel</td>
  </tr>
</table>

