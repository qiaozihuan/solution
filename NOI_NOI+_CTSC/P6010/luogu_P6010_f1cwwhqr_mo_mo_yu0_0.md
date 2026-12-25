模拟赛考的，场上 35。

$O(n^3)$ 直接暴力。

考虑贪心，对于一个点 $s$ 作为起始点 $t$ 作为终止点。

若 $a_t<a_s$，则 $s$ 要追 $t$，速度越大越好，因此考虑贪心的，能往大的地方走就往大的地方走。

反之，往速度小的走。两个东西差不多，这里说一下 $a_t<a_s$ 吧。

对于每个点，预处理出 $nxt_i$ 表示 $i$ 会走到哪。不难发现 $i$ 的可行路径为 $i\to nxt_i\to nxt_{nxt_i}\to ...$。因此可以暴力枚举预处理出来。

查询的话考虑一步步跑，跑到最远点计算即可。

时间复杂度 $\mathcal O(n^2)$

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

struct frac{
	int x,y;
	frac operator +(const frac &B)const{
		__int128 xx=(__int128)x*B.y+B.x*y;
		__int128 yy=(__int128)y*B.y;
		__int128 d=__gcd(xx,yy);
		xx/=d,yy/=d;
		return {(int)xx,(int)yy};
	}
	frac operator -(const frac &B)const{
		__int128 xx=(__int128)x*B.y-B.x*y;
		__int128 yy=(__int128)y*B.y;
		__int128 d=__gcd(xx,yy);
		xx/=d,yy/=d;
		return {(int)xx,(int)yy};
	}
	frac operator *(const frac &B)const{
		__int128 xx=(__int128)x*B.x;
		__int128 yy=(__int128)y*B.y;
		__int128 d=__gcd(xx,yy);
		xx/=d,yy/=d;
		return {(int)xx,(int)yy};
	}
	frac operator /(const frac &B)const{
		__int128 xx=(__int128)x*B.y;
		__int128 yy=(__int128)y*B.x;
		__int128 d=__gcd(xx,yy);
		xx/=d,yy/=d;
		return {(int)xx,(int)yy};
	}
	bool operator <(const frac &B)const{
		__int128 xx=(__int128)x*B.y-B.x*y;
		return xx<0;
	}
	bool operator >(const frac &B)const{
		__int128 xx=(__int128)x*B.y-B.x*y;
		return xx>0;
	}
	void print(){
		cout<<"frac "<<x<<"/"<<y<<'\n';
	}
};
frac min(frac x,frac y){
	if(x<y)return x;
	return y;
}
const int N=2e5+10;
int nxt[N],pre[N];
frac cost[N],cost2[N];
int n;
int a[N];
int q[N];
void solve(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int j=1;j<=n;j++)cin>>q[j];
	for(int i=2;i<=n;i++){
		int t=0;
		frac minx={1000000000000,1};
		for(int j=1;j<i;j++){
			if(a[i]<a[j])continue;
			frac tmp={a[i]-a[j],i-j};
			if(tmp<minx)minx=tmp,t=j;
		}
		pre[i]=t,cost[i]=minx;
	}
	for(int i=n-1;i>=1;i--){
		int t=0;
		frac minx={1000000000000,1};
		for(int j=i+1;j<=n;j++){
			if(a[i]>a[j])continue;
			frac tmp={a[j]-a[i],j-i};
			if(tmp<minx)minx=tmp,t=j;
		}
		nxt[i]=t,cost2[i]=minx;
	}
	for(int k=1;k<=n;k++)
		int s=k,t=q[k];
		if(a[t]<a[s]){
			frac ans={0x3f3f3f3f3f3f3f3f,1};
			frac now={0,1};
			while(s){
				if(a[t]>a[s])break;
				if(s>t){
					frac tmp={a[s]-a[t],s-t};
					if(!(now>tmp))ans=min(ans,tmp);
				}
				if(!nxt[s])break;
				now=cost2[s];
				s=nxt[s];
			}
			frac tmpp={0,1};ans=ans+tmpp;
			if(ans.x>2000000000000000)cout<<-1<<'\n';
			else cout<<ans.x<<'/'<<ans.y<<'\n';
		}
		else{
			frac ans={0x3f3f3f3f3f3f3f3f,1};
			frac now={0,1};
			while(s){
				if(a[s]>a[t])break;
				if(s<t){
					frac tmp={a[t]-a[s],t-s};
					if(!(now>tmp)){
						ans=min(ans,tmp);
					}
				}
				if(!pre[s])break;
				now=cost[s];
				s=pre[s];
			}
			frac tmpp={0,1};ans=ans+tmpp;
			if(ans.x>2000000000000000)cout<<-1<<'\n';
			else cout<<ans.x<<'/'<<ans.y<<'\n';
		}
	}
}
signed main(){
	solve();
}

```

正解的话，考虑时间复杂度瓶颈。查询优化是简单的，直接倍增就可以了。

预处理的话你发现斜率是递增的！因此考虑维护一个凸包，具体的，用一个单调栈即可。

代码自行完成？
