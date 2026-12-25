很简单的异或卷积做法。后文把三种属性编号为 $0,1,2$。

预处理 $F_{t=0/1/2,d,i}$ 表示只考虑 $t$ 这个属性时， $|x-y| \textcolor{red}{\le} d$ 且 $x \oplus y = i$ 的数对 $(x,y)$ 个数。枚举 $(x,y)$ 然后对 $d$ 这一维做前缀和即可。

考虑求出 $G_{d,i}$ 表示三种属性对应的距离都不超过 $d$（距离最大值不一定是 $d$），且六个数的异或和为 $i$ 的方案数。特别地，记 $G_{-1,i}=0$。可以得到这样的式子：

$$
G_{d,i}=\sum_{p \oplus q \oplus r = i} F_{0,d,p}F_{1,d,q}F_{2,d,r}\\

ANS=\sum_{d=0}^V \sum_{i=0}^V (G_{d,i}-G_{d-1,i})(d \oplus i)
$$



暴力计算 $g$ 是 $O(V^3)$ 的，但是发现 $G_d$ 实质上就是对 $F_{0,d},F_{1,d},F_{2,d}$ 这三个长度为 $V$ 的数组做两次[异或卷积](https://www.luogu.com.cn/problem/P4717)的结果。套上 FWT 模板即可做到 $O(V^2 \log V)$ 单组询问。

::::success[Code（最大点 1.4s）]
```cpp
#define N 2050
#define int long long
#define ull unsigned long long
int A[3],B[3],f[3][N][N];
void work(int *f,int t,int n){
	for(int k = 1;(k << 1) <= n;k <<= 1)
		for(int i = 0;i < n;i += (k << 1))
			for(int j = 0;j < k;j++){
				int p = f[i + j],q = f[i + j + k];
				f[i + j] = p + q,f[i + j + k] = p - q;
				if(t) f[i + j] >>= 1,f[i + j + k] >>= 1;
			}
}
void fxor(int *a,int *b,int n){
	int ok = 0;
	for(int i = 1;i < n;i++)
		if(b[i]) ok = 1;
	if(!ok){
		for(int i = 0;i < n;i++) a[i] *= b[0];
	}else{
		work(a,0,n),work(b,0,n);
		for(int i = 0;i < n;i++) a[i] *= b[i];
		work(a,1,n);
	}
}
void solve(){
	int V = max({A[0],A[1],A[2],B[0],B[1],B[2]});
	V = 1 << (__lg(V) + 1);
	for(int t = 0;t <= 2;t++){
		for(int i = 0;i < V;i++)
			for(int j = 0;j < V;j++)
				f[t][i][j] = 0;
		for(int i = 0;i <= A[t];i++)
			for(int j = 0;j <= B[t];j++)
				f[t][abs(i - j)][i ^ j]++;
		for(int i = 1;i < V;i++)
			for(int j = 0;j < V;j++)
				f[t][i][j] += f[t][i - 1][j];
	}
	ull ans = 0;
	for(int d = 0;d < V;d++){
		fxor(f[0][d],f[1][d],V);
		fxor(f[0][d],f[2][d],V);
		for(int i = 0;i < V;i++) ans += (f[0][d][i] - (d ? f[0][d - 1][i] : 0)) * (i ^ d);
	}
	cout<<ans<<endl;
}
```
::::
