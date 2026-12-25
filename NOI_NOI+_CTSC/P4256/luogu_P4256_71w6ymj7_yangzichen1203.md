感觉这题一点也不卡常啊，不知道为什么都认为是卡常题。

状压。

拿到这道题，我的第一个想法是直接维护 gcd 和 lcm，但我们发现 lcm 最大为 $10^{40}$ 的数量级，__int128 只能开到 $10^{36}$，刚好开不下。而如果使用高精度可能常数巨大，而且代码实现复杂度巨大，可能很难卡过。期望得分 $[0,100]$。

有一个显然的思路，我们可以开 $25$ 棵线段树对应 $100$ 以内 $25$ 个质数的指数，每一棵线段树支持区间覆盖，区间 chkmax/chkmin，但我们又发现这带来了 $25$ 倍常数，根本过不去。期望得分 $[30,50]$。

发现这些线段树中权值都是极小的，计算可得 $100$ 以内的 $25$ 个质数的指数之和仅为 $35$。这启示我们用 long long 直接压位，然后把 max 换成位或，把 min 换成位与，就可以实现 $O(1)$ 转移。期望得分 $100$。

值得注意的是当模数为 $1$ 时，答案为 $0$，建议直接特判掉。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 300005
#define MAXP 25
int n,m,a[MAXN];
int p[MAXP]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97};
int c[MAXP]={6,4,2,2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1};
long long f[MAXN];
void init(){
	For(i,1,100){
		int now=i;
		For(j,0,MAXP-1){
			int sum=0;
			while(now%p[j]==0){
				now/=p[j];
				sum++;
			}
			f[i]<<=c[j];
			f[i]|=((1<<sum)-1);
		}
//		cout<<i<<' '<<(bitset<35>(f[i]))<<endl;
	}
}
struct Node{
	int l,r;
	long long max,min,cov;
}tr[MAXN*4];
void update(int c){
	tr[c].max=tr[c*2].max|tr[c*2+1].max;
	tr[c].min=tr[c*2].min&tr[c*2+1].min;
}
void build(int c,int l,int r){
	tr[c].l=l;tr[c].r=r;tr[c].cov=-1;
	if(l==r){
		tr[c].max=tr[c].min=f[a[l]];
		return ;
	}
	int mid=(l+r)/2;
	build(c*2,l,mid);
	build(c*2+1,mid+1,r);
	update(c);
}
void down(int c){
	if(tr[c].cov!=-1){
		tr[c*2].min=tr[c*2].max=tr[c*2].cov=tr[c].cov;
		tr[c*2+1].min=tr[c*2+1].max=tr[c*2+1].cov=tr[c].cov;
		tr[c].cov=-1;
	}
}
void cover(int c,int l,int r,long long x){
	if(tr[c].l==l&&tr[c].r==r){
		tr[c].min=tr[c].max=tr[c].cov=x;
		return ;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(r<=mid) cover(c*2,l,r,x);
	else if(l>mid) cover(c*2+1,l,r,x);
	else cover(c*2,l,mid,x),cover(c*2+1,mid+1,r,x);
	update(c);
}
long long querymax(int c,int l,int r){
	if(tr[c].l==l&&tr[c].r==r){
		return tr[c].max;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(r<=mid) return querymax(c*2,l,r);
	else if(l>mid) return querymax(c*2+1,l,r);
	else return querymax(c*2,l,mid)|querymax(c*2+1,mid+1,r);
}
long long querymin(int c,int l,int r){
	if(tr[c].l==l&&tr[c].r==r){
		return tr[c].min;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(r<=mid) return querymin(c*2,l,r);
	else if(l>mid) return querymin(c*2+1,l,r);
	else return querymin(c*2,l,mid)&querymin(c*2+1,mid+1,r);
}
pair<int,int> decode(long long s,int Mod){
	int ans=1,cnt=1;
	dFor(i,MAXP-1,0){
		int now=(s&((1<<c[i])-1)),sum=0;
		For(j,0,c[i]-1){
			if(now&(1<<j)){
				ans=1ll*ans*p[i]%Mod;
				sum++;
			}
		}
		cnt=1ll*cnt*(sum+1)%Mod;
		s>>=c[i];
	}
	return {ans,cnt};
}
int lcm(int l,int r,int Mod){
	if(Mod==1) return 0;
	return decode(querymax(1,l,r),Mod).first;
}
int gcd(int l,int r,int Mod){
	if(Mod==1) return 0;
	return decode(querymin(1,l,r),Mod).first;
}
int query(int l,int r,int Mod){
	if(Mod==1) return 0;
	return decode(querymin(1,l,r),Mod).second;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	init();
	cin>>n>>m;
	For(i,1,n){
		cin>>a[i];
	}
	build(1,1,n);
	For(i,1,m){
		char op;
		int l,r,x;
		cin>>op>>l>>r>>x;
		if(op=='L'){
			cout<<lcm(l,r,x)<<'\n';
		}else if(op=='G'){
			cout<<gcd(l,r,x)<<'\n';
		}else if(op=='C'){
			cover(1,l,r,f[x]);
		}else if(op=='S'){
			cout<<query(l,r,x)<<'\n';
		}
	}
	return 0;
}
```
:::
