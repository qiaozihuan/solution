考虑最后如果剩下一些树会是什么样子，发现必然是任意一棵树都不能倒下（废话）。

+ 引理 1：若最后能剩下一些树，那么必然其中有最高的那棵。

> 证明：考虑反证法，任意一种不能倒下树的方案，再添加一棵最高的树，还是没有树能倒下。

令区间 $[l,r]$ 中 $h_i$ 最大的 $i$ 为 $mx$。

那我们把 $mx$ 两边的两个区间分别做完（能倒就倒），再判断 $mx$ 是否能倒。若能倒，那么整个区间都能倒下。

$mx$ 两边的两个区间变成了子问题。

+ 引理 2：$mx$ 不能向左倒，当且仅当倒下后会碰到左边缘，或者左边有不能倒下的树（右边同理）。

> 证明：显然，如果左边有比它矮的都不能倒下，它更高，更不能倒下。

这启发我们建出笛卡尔树，利用树形 DP 已经可以解决对全局的询问。先列出转移方程，令树上点 $i$ 对应的区间为 $[l,r]$，左右儿子为 $lc(i)$ 和 $rc(i)$，$[l,r]$ 中留下的树有 $f_i$ 棵：

+ 令 $p(i) = [(x_i-h_i<x_{l-1}) \lor (f_{lc(i)} > 0)]$（是否不能向左倒）
+ 令 $q(i) = [(x_i+h_i>x_{r+1}) \lor (f_{rc(i)} > 0)]$（是否不能向右倒）
+ 若 $p(i) \land q(i)$ 成立，$f_i = f_{lc(i)}+f_{rc(i)}+1$，否则 $f_i = 0$。

-----

但是询问的区间不一定是笛卡尔树上的区间。

一个套路的做法是，把一个区间的笛卡尔树画成这样的形式:

![](https://cdn.luogu.com.cn/upload/image_hosting/9by15132.png)

其中，圆点表示前缀最最大值/后缀最大值。

发现三角形表示的子树（即两个前缀最大值/后缀最大值之间的区间）都是全局笛卡尔树上存在的，这些 DP 值我们都算好了。也就是只要把 $l$ 到 $r$ 这条链给抠下来做即可。

下文以 $l$ 到 $mx$ 这条链上的贡献为例。

+ 先倍增找到深度最大的 $l'$ 满足对于 $l'$ 到 $ls(r)$ 路径上所有圆点 $i$，$q(i)$ 成立。

+ 然后再以 $l'$ 为起点，倍增找到深度最大的满足 $p(i)$ 成立的 $i$，设为 $l''$。

> 由于 $f_{lc(i)}$ 一直是 $0$（之前的点都没有贡献），也就是要找到第一个满足 $x_i-h_i<x_{l-1}$ 的点。从这个点开始对答案的贡献 $>0$。但是要特判 $l$ 本身就同时满足 $p(l)$ 和 $q(l)$ 的情况，这样一开始就有贡献。

+ 最后还是倍增，预处理后，统计 $l''$ 到 $i$ 的 DP 值贡献之和。

$r$ 到 $mx$ 的贡献同理。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int mod = 998244353;
inline int read(){
	int x=0, f=1; char ch=getchar();
	while(ch<'0' || ch>'9') { if(ch=='-') f=-1; ch=getchar(); }
	while(ch>='0' && ch<='9') x=x*10+ch-'0', ch=getchar();
	return x*f;
}
inline int lg2(int x){ return 31^__builtin_clz(x); }
int n,q,x[500005],h[500005];
int stk[500005], tp, dp[500005], sL[500005], sR[500005];
int get(int x,int y){ return h[x]==h[y]?(x<y?x:y):(h[x]>h[y]?x:y); }
int pos[21][500005], f[21][500005], g[21][500005];
int sf[21][500005], sg[21][500005], tf[21][500005], tg[21][500005];
int mf[21][500005], mg[21][500005], nxtf[21][500005], nxtg[21][500005];
int query(int l,int r){
	int p = lg2(r-l+1);
	return get(pos[p][l], pos[p][r-(1<<p)+1]);
}
int cnt, lc[500005], rc[500005];
void solve(int l,int r,int &pos){
	int mx = query(l, r); pos = mx;
	if(l==r){
		dp[l] = (sL[l]=(x[l]-h[l]<x[l-1])) && (sR[l]=(x[l]+h[l]>x[l+1]));
		return;
	}
	sL[mx] = (x[mx]-h[mx]<x[l-1]), sR[mx] = (x[mx]+h[mx]>x[r+1]);
	if(l < mx) solve(l, mx-1, lc[mx]), sL[mx] |= dp[lc[mx]];
	if(mx < r) solve(mx+1, r, rc[mx]), sR[mx] |= dp[rc[mx]];
	if(sL[mx] && sR[mx]) dp[mx] = dp[lc[mx]] + dp[rc[mx]] + 1;
}

int main(){
	n=read(),q=read();
	for(int i=1;i<=n;i++) x[i]=read(), h[i]=read();
	x[0] = x[1]; x[n+1] = x[n];
	for(int i=1;i<=n;i++) pos[0][i]=i, g[0][i]=n+1;
	g[0][n+1] = n+1;
	for(int i=1;(1<<i)<=n;i++)
		for(int j=1;j<=n-(1<<i)+1;j++) pos[i][j]=get(pos[i-1][j],pos[i-1][j+(1<<i-1)]);
	for(int i=1;i<=n;i++){
		while(tp && h[stk[tp]]<h[i]) g[0][stk[tp--]]=i;
		f[0][i]=stk[tp];
		stk[++tp]=i;
	}
	int rt = 0;
	solve(1, n, rt);
	for(int i=1;i<=20;i++){
		for(int j=0;j<=n;j++) f[i][j]=f[i-1][f[i-1][j]];
		for(int j=1;j<=n+1;j++) g[i][j]=g[i-1][g[i-1][j]];
	}
	for(int l=1;l<=n;l++){
		int l2 = g[0][l];
		if(sR[l2]) tg[0][l] = g[0][l], sg[0][l] = dp[rc[l2]]+1;
		else tg[0][l] = l;
		mg[0][l] = x[l2]-h[l2];
	}
	for(int r=1;r<=n;r++){
		int r2 = f[0][r];
		if(sL[r2]) tf[0][r] = f[0][r], sf[0][r] = dp[lc[r2]]+1;
		else tf[0][r] = r;
		mf[0][r] = x[r2]+h[r2];
	}
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++){
			if(g[i][j] > n) continue;
			if(tg[i-1][j] == g[i-1][j]){
				tg[i][j] = tg[i-1][g[i-1][j]];
				sg[i][j] = sg[i-1][j] + sg[i-1][g[i-1][j]];
			}else{
				tg[i][j] = tg[i-1][j];
				sg[i][j] = sg[i-1][j];
			}
			mg[i][j] = min(mg[i-1][j], mg[i-1][g[i-1][j]]);
		}
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++){
			if(!f[i][j]) continue;
			if(tf[i-1][j] == f[i-1][j]){
				tf[i][j] = tf[i-1][f[i-1][j]];
				sf[i][j] = sf[i-1][j] + sf[i-1][f[i-1][j]];
			}else{
				tf[i][j] = tf[i-1][j];
				sf[i][j] = sf[i-1][j];
			}
			mf[i][j] = max(mf[i-1][j], mf[i-1][f[i-1][j]]);
		}
	for(int i=1;i<=n;i++){
		int now=i;
		for(int j=20;j>=0;j--)
			if(g[j][now] <= n && tg[j][now] == g[j][now]) now = g[j][now];
		nxtg[0][i] = now;
	}
	for(int i=1;i<=n;i++){
		int now=i;
		for(int j=20;j>=0;j--)
			if(f[j][now] && tf[j][now] == f[j][now]) now = f[j][now];
		nxtf[0][i] = now;
	}
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++){
			if(g[i][j] > n) continue;
			nxtg[i][j] = max(nxtg[i-1][j], nxtg[i-1][g[i-1][j]]);
		}
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++){
			if(!f[i][j]) continue;
			nxtf[i][j] = min(nxtf[i-1][j], nxtf[i-1][f[i-1][j]]);
		}
	while(q--){
		int l=read(), r=read(), mx=query(l,r), lmx=-1, rmx=-1, len=(r-l+1);
		int ll=l, rr=r;
		if(l<mx) lmx=query(l,mx-1);
		if(mx<r) rmx=query(mx+1,r);

		int lcur = 0;
		if((x[l]-h[l]<x[l-1]) && sR[l]) lcur = 1 + dp[rc[l]];
		if(l == mx) lcur = 0;

		for(int i=20; i>=0; i--)
			if(g[i][l] <= lmx && nxtg[i][l] < lmx) l = g[i][l], lcur = 0;
		if(!lcur)
			for(int i=20; i>=0; i--)
				if(g[i][l] <= lmx && mg[i][l] >= x[ll-1]) l = g[i][l];
		for(int i=20;i>=0;i--)
			if(g[i][l] <= lmx) lcur += sg[i][l], l = g[i][l];
		// --------
		int rcur = 0;
		if(sL[r] && (x[r]+h[r]>x[r+1])) rcur = dp[lc[r]] + 1;

		if(r == mx) rcur = 0;
		for(int i=20; i>=0; i--)
			if(f[i][r] >= rmx && nxtf[i][r] > rmx) r = f[i][r], rcur = 0;
		if(!rcur)
			for(int i=20; i>=0; i--)
				if(f[i][r] >= rmx && mf[i][r] <= x[rr+1]) r = f[i][r];
		for(int i=20;i>=0;i--)
			if(f[i][r] >= rmx) rcur += sf[i][r], r = f[i][r];
		// --------
		int pL = (x[mx]-h[mx]<x[ll-1]) || lcur, pR = (x[mx]+h[mx]>x[rr+1]) || rcur;
		if(pL && pR) printf("%d\n", len-(lcur+rcur+1));
		else printf("%d\n", len);
	}
	return 0;
}
```
