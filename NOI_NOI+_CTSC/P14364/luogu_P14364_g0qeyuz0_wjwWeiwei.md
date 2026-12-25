没调完，还没写暴力，何意味？


考虑倒着 dp。设 $f_{i,j,k}$ 表示考虑了第 $[i,n]$ 天，强制 $[1,i-1]$ 有 $j$ 个人未被录用，在第 $[i,n]$ 已钦定了 $k$ 个 $c\le j$ 的人的方案数。 
这里加上一个延后钦定的状态，而直到 $j$ 发生变化时我们才去决定 $c=j$ 的人的所属位置。





设出状态后转移就较为显然了。记 $cnt_i$ 为 $\sum_{j=1}^n[c_j=i]，suf_i=\sum_{j=i}^ncnt_j$。


当 $s_i=1$ 时，有：


$$\large f_{i,j,k}\leftarrow f_{i+1,j,k}(suf_{j+1}-(n-i-k))$$


（即不作钦定，选择一个 $>j$ 的 $c$ 填到 $i$ 处）


$$\large f_{i,j-1,k+1-l}\leftarrow f_{i+1,j,k}\binom{cnt_j}{l}l!\binom{k}{l}$$


（枚举一个 $l\in [0,cnt_j]$ 表示选择了 $l$ 个 $c=j$ 的数填到 $[i+1,n]$，因为现在第 $i$ 个位置的 $c$ 的限制是 $\le j-1$ 所以不能填到 $i$ 处。）


当 $s_i=0$ 时，有：


$$\large f_{i,j-1,k+1-l}\leftarrow f_{i+1,j,k}\binom{cnt_j}{l}l!\binom{k}{l}$$


$$\large f_{i,j-1,k-l}\leftarrow f_{i+1,j,k}(suf_{j+1}-(n-i-k))\binom{cnt_j}{l}l!\binom{k}{l}$$


$$\large f_{i,j-1,k-l}\leftarrow f_{i+1,j,k}\binom{cnt_j}{l+1}(l+1)!\binom{k}{l}$$


（以上分讨仅与第 $i$ 个位置是否 $<j,>j,=j$ 有关，不加赘述。）


答案即 $f_{1,0,cnt_0}(cnt_0)!$


写完 T3 后就会了，但是调试了很久都没有成功，获得光荣的 0 分。


好像可以正着？
