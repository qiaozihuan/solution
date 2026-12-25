### [传送门](https://luogu.com.cn/problem/P7432)

### 叠甲
这是本蒟蒻的第一篇题解，个人功力不是很深厚，写的不好请见谅，如有错误欢迎大家指出。

### 正文
看到区间操作，想到用数据结构维护。题目要求是在线的，故不可以像 P6240 一样离线下来分治求答案，需要预处理。奇奇怪怪的东西用分块处理最方便了。

对于多重背包，用二进制拆分或用单调队列优化即可。

如何预处理才能比较高效地实现预处理和查询呢？
### 想法1
取块长为 $\sqrt{n}$，整个序列将被分为 $\sqrt{n}$ 块。

记 $f_{i,j,x}$ 为花费 $x$ 的代价时，第 $i$ 块到第 $j$ 块的物品对答案的最大贡献。

从前往后求背包数组，每处理一个块就向前扫一次，即可求出所有的 $f_{i,j}$。预处理时间复杂度为 $\Theta(nm\sqrt{n})$。

对于每个询问 $[l,r]$，设 $l,r$ 所在块分别为 $P,Q$。我们已知整块 $f_{1,P-1}$ 和 $f_{Q+1,\sqrt n}$ 的答案。对于散块 $[L[P],l-1]$、$[r+1,R[Q]]$，将其暴力加入，最后用$\Theta(m)$ 时间合并 $f_{1,P-1}$ 和$f_{Q+1,\sqrt n}$，单次查询的时间复杂度 $\Theta(m^2+m\sqrt n)$，甚至不如暴力的 $\Theta(nm)$。交到 loj 上，开了-Ofast 一个点都要两秒，[记录](https://loj.ac/s/2076136)。

### 想法2
将整块分为两部分，这样做在合并的过程中做了许多无用功。

考虑在预处理的时候就求出 $f_{1,i}$ 加上 $f_{j,\sqrt n}$ 的答案。可以发现前者从前往后扫一次数据就可以求出；对于后者，每处理一个块就从后往前扫一次就可以求出。重新定义 $f$ 数组，记 $f_{i,j,x}$ 表示花费 $x$ 的代价时，在 $[1,i] \cup [j,\sqrt n]$ 块内的物品对答案的贡献。预处理时间复杂度为 $\Theta(nm\sqrt n)$。

预处理时间复杂度与先前的没有区别，那么查询呢？已知整块的答案，散块暴力加入即可。由于不需要合并 $f$ 数组，故单次查询的时间复杂度为 $\Theta(m\sqrt n)$，比先前好上不少。

本人用了二进制优化来处理多重背包。程序的总时间复杂度为 $\Theta(\sum m(n+q)\sqrt n)$，空间复杂度为 $\Theta(nm)$。此处 $n=\sum \log {c_i}$。

### 核心代码
```
inline void init() {
    //预处理
    memset(f,0,sizeof(f));
    memset(g,0,sizeof(g));
    len=sqrt(n),t=(cnt-1)/len+1;
    for(int i=1;i<=t;i++)L[i]=(i-1)*len+1,R[i]=min(i*len,cnt);
    //将物品分块 
    for(int i=0;i<=t;i++){
		for(int j=L[i];j<=R[i];j++)
            for(int p=1000;p>=a[j].w;p--)
                g[p]=max(g[p],a[j].v+g[p-a[j].w]);
            // 1~i 的背包数组 
        memcpy(f[i][t+1],g,sizeof(g));
		for(int o=t;o>=i;o--){
			memcpy(f[i][o],f[i][o+1],sizeof(f[i][o+1]));
    		for(int j=L[o];j<=R[o];j++)
    			for(int p=1000;p>=a[j].w;p--)
    				f[i][o][p]=max(f[i][o][p],a[j].v+f[i][o][p-a[j].w]);
    			// j~sqrt(n) 的背包数组 
		}
    }
}
inline void query(int l, int r) {
    int P=(l-1)/len+1,Q=(r-1)/len+1;
    memcpy(g,f[P-1][Q+1],sizeof(g));
    //获取整块 
    for(int i=L[P];i<l;i++)
        for(int j=m;j>=a[i].w;j--)
            g[j]=max(g[j], g[j-a[i].w]+a[i].v);
    for (int i=r+1;i<=R[Q];i++)
        for (int j=m;j>=a[i].w;j--)
            g[j]=max(g[j],g[j-a[i].w]+a[i].v);
    //加入散块 
    for (int i=1;i<=m;i++)ans=(ans+g[i])%mod,ans1^=g[i]; 
    return;
}
```
