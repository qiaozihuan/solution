## [P14396 [JOISC 2016] 棋盘游戏 / Solitaire - 洛谷](https://www.luogu.com.cn/problem/P14396)

首先有解的充要就是第一行和第三行不存在连续的 `xx`，且四个角必须为 `o`。

考虑到第一行和第三行的 `x` 变成 `o` 是没有限制的，有限制的是第二行，且这个限制和相邻两个 `x` 填入的时刻的大小关系有关。

不妨先按第二行连续的 `x` 分段，每段的方案是独立的，最后用多重组合数合并方案即可。

考虑每段的方案数，由于与相邻的大小关系有关，且我们是对满足条件的排列计数，可以把排名计进状态里顺序 DP。

设 $f_{i,j,0/1}$ 表示考虑完前 $i$ 列，第 $i$ 列的第二行的 `x` 填入的时间在前 $i$ 列所有 `x` 中排名为 $j$，且指定第 $i+1$ 列的第二行填入时间 $t_{i+1}$ 是 $t_{i+1}<t_i$ 还是 $t_{i+1}>t_i$。

转移时要考虑第一行与第三行的 `x` 的填入时间，当满足 $t_{i-1}<t_{i}$ 且 $t_{i}>t_{i+1}$ 时，第一行和第三行没有限制；否则要限制第一行与第三行的填入时间在第二行之前。

转移可以用前缀和后缀和优化，复杂度 $O(n^2)$。

::::success[AC 代码]
```cpp
using Binom::binom;
using Binom::fac;
using Binom::inv;
using Binom::pow1;
int n;

char a[3][N];
int f0[N*3],f1[N*3],g0[N*3],g1[N*3];
int t0[N*3],t1[N*3];

void Main() {
	Binom::init();
	cin>>n;
	read_str(a[0]+1);
	read_str(a[1]+1);
	read_str(a[2]+1);
	if(a[0][1]=='x'||a[0][n]=='x'||a[2][1]=='x'||a[2][n]=='x') return No();
	fo(i,1,n-1) {
		if(a[0][i]=='x'&&a[0][i+1]=='x') return No();
		if(a[2][i]=='x'&&a[2][i+1]=='x') return No();
	}
	int C=0;
	fo(i,1,n) {
		C+=a[0][i]=='x';
		C+=a[1][i]=='x';
		C+=a[2][i]=='x';
	}
	int ans=fac[C];
	for(int l=1;l<=n;++l) {
		if(a[1][l]=='o') {
			continue;
		}
		int r=l;
		while(r<n&&a[1][r+1]=='x') ++r;
		memset(f0,0,sizeof f0);
		memset(f1,0,sizeof f1);
		f0[0]=1;
		C=0;
		fo(i,l,r) {
			memset(g0,0,sizeof g0);
			memset(g1,0,sizeof g1);
			
			fo(j,1,C) inc(f0[j],f0[j-1]);
			fd(j,C,1) inc(f1[j-1],f1[j]);

			memset(t0,0,sizeof t0);
			fo(j,1,C+1) t0[j]=f0[j-1];
			
			int t=(a[0][i]=='x')+(a[2][i]=='x');

			fo(p,1,t) {
				memset(t1,0,sizeof t1);
				fo(j,1,C+p) {
					inc(t1[j],mul(t0[j],C+p-j+1));
					inc(t1[j+1],mul(t0[j],j));
				}
				memcpy(t0,t1,sizeof t0);
			}
			fo(j,1,C+t+1) inc(g1[j],t0[j]);

			memset(t0,0,sizeof t0);
			memset(t1,0,sizeof t1);
			fo(j,1,C+1) t0[j]=add(f0[j-1],f1[j]);
			fo(j,1,C+1) t1[j]=f1[j];

			fo(j,1,C+1) inc(g0[j+t],mul(t0[j],mul(fac[t],binom(j-1+t,t))));
			fo(j,1,C+1) inc(g1[j+t],mul(t1[j],mul(fac[t],binom(j-1+t,t))));

			C+=t+1;
			memcpy(f0,g0,sizeof f0);
			memcpy(f1,g1,sizeof f1);
		}
		ans=mul(ans,inv[C]);
		int sum=0;
		fo(j,1,C) inc(sum,f1[j]);
		ans=mul(ans,sum);
		l=r;
	}
	cout<<ans<<'\n';
}
```
::::
