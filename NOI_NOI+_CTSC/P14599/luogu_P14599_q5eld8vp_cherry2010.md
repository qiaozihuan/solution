# Solution

弱化版 Link：[CF1093F Vasya and Array](https://www.luogu.com.cn/problem/CF1093F)。

考虑 $O(nk)$ 的弱化版做法。设 $f_{i,j}$ 表示前 $i$ 个数以 $j$ 结尾的合法方案数。预处理 $lst_{i,j}$ 表示 $i$ 前最小的左端点使得 $[lst_{i,j},i]$ 可以全部填入 $j$。则转移方程为：

$$f_{i,j}=\sum_{k=\max(lst_{i,j}-1,i-len+1)}^{i-1}\bigg(\sum_{c=1}^Kf_{k,c}\bigg)-f_{k,j}$$

即减去选择相同的数拼接的情况。

考虑优化。令 $a\neq -1$ 的位置为关键点，其权值为关键值。容易观察到 $f_i$ **最多只有两种值**：当 $i$ 为关键点时只有 $f_{i,a_i}\neq 0$；否则设 $c$ 为 $i$ 前最后一个关键点，则所有 $j\neq a_c$ 的 $f_{i,j}$ 相同。

（为方便描述，下面会引入大量的定义，并存在不少的分讨，文字解释不清楚的地方强烈建议画图理解。因为是考场做法所以可能会有些弯弯绕绕，笔者表达能力不足之处还请见谅/kel。）

因此设 $pre_i$ 表示 $[1,i]$ 中最后一个关键点，$suf_i$ 表示 $[i,n]$ 中第一个关键点，$num_i$ 表示 $a_{pre_i}$，$lst_i$ 表示 $i$ 前第一个**不等于** $a_i$ 的关键点。

以此优化状态，改设 $f_{i,0/1}$ 表示 $a_i$ 是否等于 $num_i$ 时的合法方案数。考虑转移，若 $j+1$ 可以作为 $a_i$ 的同色连续段起点，则每次可以从 $f_j$ 更新 $f_i$。稍加推导可以发现转移系数与 $num_i,num_j$ 是否相等有关，考虑分讨转移。设 $(i,l,r,j=0/1)$ 表示用 $f_{[l,r],0/1}$ 更新 $f_{i,j}$，$c$ 表示 $f_{[l,r],0/1}$ 的末段权值。则有：

+ 当 $num_i=num_{[l,r]}$ 时，
  
  + 当 $j=0$ 时，一定有 $a_i=-1$，从 $c=num_i$ 或 $c\neq num_i$ 都可以转移。其中第二种情况满足 $a_i\neq num_i\wedge a_i\neq c$，因此 $a_i$ 有 $K-2$ 中取值，即 $f_{i,0}\leftarrow \sum_{k=l}^rf_{k,1}+(K-2)\times\sum_{k=l}^rf_{k,0}$；
  
  + 当 $j=1$ 时，可以从 $c\neq num_i$ 转移，即 $f_{i,1}\leftarrow (K-1)\times\sum_{k=l}^rf_{k,0}$。

+ 当 $num_i\neq num_{[l,r]}$ 时，显然填入的 $a_i=num_i$，
  
  + 当 $j=0$ 时，显然不符合 $f$ 的定义；
  
  + 当 $j=1$ 时，容易发现和 $num_i=num_{[l,r]}$ 且 $j=0$ 是一样的。

维护 $g$ 表示 $f$ 的前缀和即可 $O(1)$ 转移。设 $l$ 表示 $len$ 的条件下可以延伸到的最小左端点，显然 $l=\max(1,i-len+2)$。分讨 $[l,i]$ 的 $num$ 值，具体情况如下（如果不想看文字可以直接看图）：

+ 若区间内不存在关键点，或区间内有且仅有一种等于 $a_{pre_{l-1}}$ 的关键值：$[l-1,i]$ 的 $num$ 相等。

+ 否则若区间内有且仅有一种关键值 $x$：$[suf_l,i]$ 的 $num$ 相等，$[l-1,suf_l-1]$ 的 $num$ 相等且不等于 $num_i$。

+ 否则区间内有多种关键值：设区间内从后往前出现的前两种关键值为 $x,y$，则 $x$ 最后一次出现的位置为 $pre_x$，$y$ 最后一次出现的位置为 $p=lst_{pre_x}$，$x$ 在 $p$ 之后的第一次出现位置为 $suf_{p+1}$。显然区间 $[l-1,p-1]$ 不能转移到 $i$，而 $[suf_{p+1},i]$ 的 $num$ 相等，$[p,suf_{p+1}-1]$ 的 $num$ 相等且不等于 $num_i$。

建议画图理解，这里以最后一种转移为例：

![](https://pic.imgdb.cn/i/033oXcUovz36Dn0BjcUAUz.png)

按照分讨实现是简单的。

最后注意，在从 $0$ 转移时，默认 $0$ 处的取值有 $K$ 种，考虑钦定 $a_0=a_{suf_1}$，则根据转移方程，最后需要除以 $K-1$。

时间复杂度 $O(n)$。

# Code

$O(nk)$:

```
namespace Q1 { // Force
	vector<int> lst[N],f[N],g[N];
	void solve() {
		for(int i=0;i<=n;i++) lst[i].resize(K+5),f[i].resize(K+5),g[i].resize(K+5);
		for(int i=1;i<=K;i++) lst[0][i]=1;
		for(int i=1;i<=n;i++) { // lst[i][j] 表示 i 前 j 的连续段最多可以延续到的位置 
			for(int j=1;j<=K;j++) lst[i][j]=lst[i-1][j];
			if(a[i]!=-1) for(int j=1;j<=K;j++) if(j!=a[i]) lst[i][j]=i+1;
		}
		for(int i=1;i<=K;i++) g[0][i]=1;
		for(int i=1;i<=n;i++) {
			int sum=0;
			for(int j=1;j<=K;j++) { // f[i][j] 表示 a[i]=j 的方案数 
				int to=max(lst[i][j],i-lim+2);
				if(to<=i) f[i][j]=Del(g[i-1][j],(to<2?0:g[to-2][j]));
				sum=Add(sum,f[i][j]);
			}
			for(int j=1;j<=K;j++) g[i][j]=Add(g[i-1][j],Del(sum,f[i][j])); // g[i][j] 表示 a[i]!=j 的方案数前缀和 
		}
		int ans=0;
		for(int i=1;i<=K;i++) ans=Add(ans,f[n][i]);
		printf("%d\n",ans);
	}
}
```

$O(n)$:

```
namespace Q2 {
	int pre[N],suf[N],lst[N],f[N][2],g[N][2];
	long long ksm(long long x,long long k) {
		long long res=1;
		while(k) {
			if(k&1) res=res*x%mod;
			x=x*x%mod;
			k>>=1;
		}
		return res;
	}
	void get0(int i,int l,int r) { // 从 l,r 转移到 f[i][0]
		// 此时一定有 [l,r] 对应的 num 等于 num[i] 且 a[i]=-1
		if(l>r) return;
		f[i][0]=Add(f[i][0],Del(g[r][1],g[l-1][1]));
		f[i][0]=Add(f[i][0],1ll*Del(g[r][0],g[l-1][0])*(K-2)%mod);
	}
	void get1(int i,int l,int r,bool fl) { // 从 l,r 转移到 f[i][1] 且 fl 表示 [l,r] 对应的 num 是否等于 num[i] 
		if(l>r) return;
		if(fl) f[i][1]=Add(f[i][1],1ll*Del(g[r][0],g[l-1][0])*(K-1)%mod);
		else {
			f[i][1]=Add(f[i][1],1ll*Del(g[r][0],g[l-1][0])*(K-2)%mod);
			f[i][1]=Add(f[i][1],Del(g[r][1],g[l-1][1]));
		}
	}
	void solve() {
		for(int i=1;i<=n;i++) pre[i]=(a[i]==-1?pre[i-1]:i);
		suf[n+1]=n+1;
		for(int i=n;i>=1;i--) suf[i]=(a[i]==-1?suf[i+1]:i);
		for(int i=1;i<=n;i++) { // i 前第一个不等于 a[i] 的有值处 
			if(a[i-1]==-1) lst[i]=(a[i]==a[lst[i-1]]?lst[lst[i-1]]:lst[i-1]);
			else if(a[i-1]==a[i]) lst[i]=lst[i-1];
			else lst[i]=i-1;
		}
		g[0][0]=g[0][1]=1;
		for(int i=1;i<=n;i++) {
			int l=max(1,i-lim+2);
			get0(i,max(l-1,pre[i]),i-1);
			if(l>=pre[i]+1||!lst[pre[i]]||(lst[pre[i]]<l&&a[pre[l-1]]==a[pre[i]])) get1(i,l-1,i-1,1);
			else if(lst[pre[i]]<l) get1(i,suf[l],i-1,1),get1(i,l-1,suf[l]-1,0);
			else get1(i,suf[lst[pre[i]]+1],i-1,1),get1(i,lst[pre[i]],suf[lst[pre[i]]+1]-1,0);
			g[i][0]=Add(g[i-1][0],f[i][0]);
			g[i][1]=Add(g[i-1][1],f[i][1]);
		}
		int ans=Add(f[n][1],1ll*f[n][0]*(K-1)%mod);
		ans=1ll*ans*ksm(K-1,mod-2)%mod; // 除去在 0 处多算的 
		printf("%d\n",ans);
	}
}
```
