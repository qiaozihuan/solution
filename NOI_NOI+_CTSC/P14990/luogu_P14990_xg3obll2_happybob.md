不难看出确定 $S,T$ 后只需要将对应行列全染成同色即可最小化不美观度，答案即为 $a,b \notin S$ 且 $c,d \notin T$ 的满足条件四元组 $(a,b,c,d)$ 个数。

直接枚举所有满足条件四元组，直接做高维前缀和状物即可做到 $O(2^{n+m}(n+m))$，很蠢。

枚举 $S$，枚举四元组 $a,b,c,d$，将问题转到 $T$ 一维上，现在相当于要做高维前缀和，但是初始非 $0$ 的位置 $w_i$ 必定满足 $|i|=2$。即对于所有 $T$ 求 $\sum \limits_{x<y,x\in T,y\in T} w_{x,y}$。

记其为 $f_T$。考虑每次删去 $T$ 的 $\mathrm{lowbit}$。

有 $f_T=f_{T\setminus\{\mathrm{lowbit}(T)\}}+\sum \limits_{x \in T,x \neq \mathrm{lowbit}(T)} w(\mathrm{lowbit}(T),x)$。

只需要求 $\sum \limits_{x \in T,x \neq \mathrm{lowbit(T)}} w(\mathrm{lowbit}(T),x)$。记其为 $g_T$，每次从 $T$ 中删去除 $\mathrm{lowbit}$ 后最低的 $1$ 即可递推。

总复杂度 $O(2^{n+m}+2^nn^2m^2)$。
