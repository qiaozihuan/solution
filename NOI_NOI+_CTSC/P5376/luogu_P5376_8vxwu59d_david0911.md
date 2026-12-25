计算的是走出棋盘的方案数，不太好。考虑在题中给出的移动方式下，走出棋盘后仅有一种方式走到 $(N+1,M+1)$，走到 $(N+1,M+1)$ 的一种方案又唯一对应着一种走出棋盘的方式。故只需计算走到 $(N+1,M+1)$ 的方案数。

但是又因为从 $(1,1)$ 出发，所以可以等价于从 $(0,0)$ 走到 $(N,M)$。

先不考虑障碍。考虑求出从 $(0,0)$ 走到 $(n,m)$ 的方案数。

卒可以向右上方走，这不好。先枚举有 $i$ 步向右上方走，剩下的只能向右或向上走。那么现在一共会走 $n-i+m-i+i=n+m-i$ 步，考虑将这 $i$ 步放进去，剩下的再经典格路计数，写出式子，$\sum\limits_{i\ge 0}\dbinom{n+m-i}{i}\dbinom{n+m-2i}{n-i}$。

然后现在考虑障碍，显然要容斥。设 $g_S$ 表示钦定经过 $S$ 中的障碍的方案数，那么答案即 $\sum\limits_{S}(-1)^{|S|}g_S$。这个可以考虑设 $f_S$ 表示恰好经过 $S$ 中的障碍的方案数，所求即为 $f_{\emptyset}$，然后子集反演得到。或者考虑经典容斥。

然后就可以将障碍排序，然后预处理任意两个障碍之间的方案数，做容斥就好了。组合数可以用 Lucas 定理算。

时间复杂度大概是 $O(k^2\min(n,m)+2^kk)$。


```cpp
#include<bits/stdc++.h>

using namespace std;

using i64=long long;

constexpr int maxk=25,mo=59393;
int n,m,k,fac[mo+10],ifac[mo+10],f[maxk][maxk];
struct PT{
	int x,y;
	bool operator<(const PT &tmp)const{
		return x==tmp.x?y<tmp.y:x<tmp.x;
	}
}p[maxk];

int ksm(int a,int b){
	int rs=1;for(;b;b>>=1,a=(i64)a*a%mo) if(b&1) rs=(i64)rs*a%mo;return rs;
}

void prework(){
	fac[0]=1;for(int i=1;i<mo;++i) fac[i]=(i64)fac[i-1]*i%mo;
	
	ifac[mo-1]=ksm(fac[mo-1],mo-2);for(int i=mo-1;i;--i) ifac[i-1]=(i64)ifac[i]*i%mo;
}

int C(int a,int b){
	if(b>a||b<0) return 0;
	return (i64)fac[a]*ifac[b]%mo*ifac[a-b]%mo;
}

int Lc(int a,int b){
	if(b>a||b<0) return 0;
	if(!b) return 1;
	return (i64)Lc(a/mo,b/mo)*C(a%mo,b%mo)%mo;
}

int qry(int a,int b){
	int lim=min(a,b),rs=0;
	for(int i=0;i<=lim;++i) rs=(rs+(i64)Lc(a+b-i,i)*Lc(a+b-2*i,a-i)%mo)%mo;
	return rs;
}

int calc(int s){
	int flg=1,rs=1,lst=0;
	for(int i=0;s>>i;++i){
		if((s>>i)&1){
			rs=(i64)rs*f[lst][i+1]%mo;lst=i+1;flg=-flg;
		}
	}
	rs=(i64)rs*f[lst][k]%mo;
	return (rs*flg+mo)%mo;
}

int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;for(int i=1;i<=k;++i){
		cin>>p[i].x>>p[i].y;p[i].x--;p[i].y--;
	}
	
	prework();
	k++;p[k].x=n,p[k].y=m;
	sort(p+1,p+k+1);
	for(int i=0;i<k;++i) for(int j=i;j<=k;++j) f[i][j]=qry(p[j].x-p[i].x,p[j].y-p[i].y);
	
	int ans=0;
	for(int s=0;s<(1<<(k+1));++s) ans=(ans+calc(s))%mo;
	
	cout<<ans<<endl;
	return 0;
} 
```
