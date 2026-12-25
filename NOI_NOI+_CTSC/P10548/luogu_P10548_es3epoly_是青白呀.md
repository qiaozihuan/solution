观察到 $n\leq 20$，直接的思路是枚举每一个星球集合 $S$，计算这一个集合里的星球在一个周期里的共线次数。这里我们简单地设 $T=\prod t_i$，不难发现 $T$ 一定是星球运动最小正周期的倍数。

不妨先考虑两个星球与母恒星共线的情况：设 $t_{S_1}<t_{S_2}$，则 $v_1=\frac {1}{t_{S_1}}$，$v_2=\frac{1}{t_{S_2}}$，则共线的周期为 $\frac{\frac 12}{v_1-v_2}=\frac{t_{S_1}t_{S_2}}{2(_{S_2}-t_{S_1})}$，则在 $T$ 的时间里，其共线次数为 $2(t_{S_2}-t_{S_1})\times \frac{T}{t_{S_1}t_{S_2}}$。

三个星球共线的情况，实际上等价于 $S_1$ 和 $S_2$ 共线的同时，$S_1$ 和 $S_3$ 共线。由于初始时任意星球都共线，因此它们的共线次数为 $\gcd(2(t_{S_2}-t_{S_1})\times \frac{T}{t_{S_1}t_{S_2}},2(t_{S_3}-t_{S_1})\times \frac{T}{t_{S_1}t_{S_3}})$。

以此类推，$n$ 个星球共线，实际上等价于 $S_2\sim S_n$ 的所有星球同时与星球 $S_1$ 共线。因此，对于星球集合 $S$，它们共线的次数为 $\gcd_{i=2}^{|S|} 2(t_{S_i}-t_{S_1})\times \frac{T}{t_{S_i}t_{S_1}}$。

考虑如何处理上面这个式子。先把公因数 $2$ 提出来，然后可以预处理出每一个 $t_i-t_1$ 和 $\frac{T}{t_it_1}$ 的质因数集合。发现它们乘起来之后，不同质因数的个数 $w$ 很少，因此我们可以通过暴力合并的方式求得上面这个式子对 $10^9+7$ 取模的值。通过 dp 不难在 $O(2^n(n+w))$ 的复杂度内算出每个星球集合 $S$ 共线发生的次数。

注意到此处算出来的次数并没有限制其它集合外的星星是否参与共线。因此，我们还需要计算共线的所有星星恰好等于某个集合的次数，可以直接用 IFWT 在 $O(n2^n)$ 的复杂度内还原。最终用得到的次数除掉 $T$ 即可求出每一年的平均共线次数，然后乘上对应权值并求和即可。

时间复杂度 $O((n+w)2^n)$，空间复杂度 $O(w2^n)$。有点卡空间，实测出 $w$ 取 $45$ 即可通过。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) x*2
#define rs(x) x*2+1
#define lowbit(x) x&(-x)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second 
using namespace std;
typedef long long ll;
const int N=25,M=(1<<20)+5,mo=1e9+7,inf=1e9+7;
inline void read(int &p){
	int x=0,w=1;
	char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
ll quick_power(ll base,int x){
	ll res=1;
	while(x){
		if(x&1)res*=base,res%=mo;
		base*=base,base%=mo;
		x>>=1;
	}
	return res;
}
int n,t[N],w[N];
struct divi{
	pii d[45];
	int cntd=0;
	friend divi operator+(divi x,divi y){//对两个大数做乘积，合并质因数集合
		divi res;
		rep(i,1,x.cntd){
			bool exi=0;
			rep(j,1,y.cntd){
				if(x.d[i].fir==y.d[j].fir)y.d[j].sec+=x.d[i].sec,exi=1;
				if(exi)break;
			}
			if(!exi)res.d[++res.cntd]=x.d[i];
		}
		rep(j,1,y.cntd)
		    res.d[++res.cntd]=y.d[j];
		sort(res.d+1,res.d+res.cntd+1);
		return res;
	}
}num[N],dif[N][N],dv[N][N],pre[M];
divi getd(int x){//求质因数集合
	divi res;
	rep(i,2,sqrt(x)){
		if(x<i)break;
		int cnt=0;
		while(x%i==0)
		    x/=i,cnt++;
		if(cnt)res.d[++res.cntd]=mp(i,cnt);
	}
	if(x!=1)res.d[++res.cntd]=(mp(x,1));
	return res;
}
int cntr;
divi getgcd(divi x,divi y){//合并质因数集合，求gcd.
	divi res;
	int nw=1;
	rep(i,1,x.cntd){
		while(nw<=y.cntd&&y.d[nw].fir<x.d[i].fir)
		    nw++;
		cntr++;
		if(y.d[nw].fir==x.d[i].fir)res.d[++res.cntd]=mp(x.d[i].fir,min(x.d[i].sec,y.d[nw].sec));
	}
	return res;
}
ll cnts[M];
int tot;
ll count(divi x){
	ll res=1;
	rep(i,1,x.cntd)
	    res=res*quick_power(x.d[i].fir,x.d[i].sec)%mo;
	return res;
}
void IFWT(ll *f){
	rep(i,1,n){
		repp(st,tot,1){
			if(!((st>>(i-1))&1))continue;
			int nw=st^(1<<(i-1));
			cnts[nw]=(cnts[nw]-cnts[st]+mo)%mo; 
		}
	}
}
signed main(){
	read(n),tot=(1<<n)-1;
	rep(i,1,n) 
	    read(t[i]);
	rep(i,2,n)
	    read(w[i]);
	rep(i,1,n)
	    num[i]=getd(t[i]);
	rep(i,1,n-1){//count the devisors
		rep(j,i+1,n){
			dif[i][j]=getd(t[j]-t[i]);
			rep(k,1,n)
			    if(i!=k&&j!=k)dv[i][j]=dv[i][j]+num[k];
			dv[i][j]=dv[i][j]+dif[i][j];
		}
	}
	rep(st,1,tot){
		int nnum=__builtin_popcount(st);
		if(nnum==1)continue;
		int fir=0;
		vector<divi>nwres[2];
		rep(i,1,n){
			if(!((st>>(i-1))&1))continue;
			if(!fir)fir=i;
			break;
		}
		repp(i,n,1){
		    if(!((st>>(i-1))&1))continue;
		    int nw=st^(1<<(i-1));
		    if(nnum==2)pre[st]=dv[fir][i];
		    else pre[st]=getgcd(pre[nw],dv[fir][i]);
		    break;
		}
		cnts[st]=2*count(pre[st])%mo;
    }
	IFWT(cnts);
	//get the ans.
	ll ans=0,mult=1;
	rep(i,1,n)
	    mult*=t[i],mult%=mo;
	mult=quick_power(mult,mo-2);
	repp(st,tot,1){
		int nnum=__builtin_popcount(st);
		if(nnum==1)continue;
		ans+=w[nnum]*cnts[st]%mo*mult%mo;
		ans%=mo;
	}
	printf("%lld\n",ans);
	return 0;
}
```
