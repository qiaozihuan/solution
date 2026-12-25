赛后五分钟过了。

---

看到这个乘积形式，不难想到把所有数乘起来很优。分讨一下：

- $0$ 显然不能单独作为一组，而且放在其他组里不影响，所以可以忽略。（注意特判全 $0$）
- $1$ 乘了相当于没乘，所以要尽量异或到其他数里。奇数肯定不优，偶数相当于加 $1$。这样总和和一定，肯定是加在较小的偶数里合适。令 $1$ 的数量为 $k$，这个问题就是**区间前 $k$ 小的乘积**。主席树维护。
- 一组最多一个 $2$ 及以上的数。因为显然 $2x \ge x+2 \ge x\oplus 2(x\ge 2)$，并且能推广到更大的数。

结束了。

:::success[代码]
```cpp
/*
5 5
998244352 1 998244352 114514 1919810
1 2
2 3
3 4
4 5
2 2
*/
#include<bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll> 
using namespace std;
const int N=5e5+7,inf=1e9+7,mod=998244353;
int n,m,q,a[N],l,r,idx,rt[N],cnt;
ll inv[N],inv_[N],sum[N],rk[N];
pll p[N];
struct node{
	int l,r,v,v_;//个数 
	ll c,c_,inv,inv_;//积 
}t[N*25];
inline ll f_pow(ll a,ll b){
	ll w=a,ans=1;
	while(b){
		if(b&1) ans*=w,ans%=mod;
		w*=w,w%=mod,b>>=1;
	}
	return ans;
}
inline int init(int l,int r){
	int mid=l+r>>1,pos=++idx;
	t[pos].c=t[pos].c_=t[pos].inv=t[pos].inv_=1;
	if(l==r) return pos;
	t[pos].l=init(l,mid),t[pos].r=init(mid+1,r);
	return pos;
}
inline void up(int pos){
	t[pos].c=(t[t[pos].l].c*t[t[pos].r].c)%mod;
	t[pos].c_=(t[t[pos].l].c_*t[t[pos].r].c_)%mod;
	t[pos].inv=(t[t[pos].l].inv*t[t[pos].r].inv)%mod;
	t[pos].inv_=(t[t[pos].l].inv_*t[t[pos].r].inv_)%mod;
	t[pos].v=t[t[pos].l].v+t[t[pos].r].v;
	t[pos].v_=t[t[pos].l].v_+t[t[pos].r].v_;
}
inline int add(int l,int r,int k,int pos_){
	int mid=l+r>>1,pos=++idx;
	t[pos]=t[pos_];
	if(l==r){
		t[pos].v++;
		(t[pos].c*=rk[l])%=mod;
		(t[pos].inv*=inv[l])%=mod;
		if(rk[l]==mod-1) t[pos].v_++;
		else{
			(t[pos].c_*=(rk[l]+1))%=mod;
			(t[pos].inv_*=inv_[l])%=mod;
		}
		return pos;
	}
	if(k<=mid) t[pos].l=add(l,mid,k,t[pos_].l);
	else t[pos].r=add(mid+1,r,k,t[pos_].r);
	up(pos);return pos;
}
inline void modi(int l,int r,int k,int x,int pos){
	int mid=l+r>>1;
	if(l==r){
		t[pos].v+=(x==1),t[pos].c=x;
		return;
	}
	if(k<=mid) modi(l,mid,k,x,t[pos].l);
	else modi(mid+1,r,k,x,t[pos].r);
	up(pos);
}
inline pll query(int l,int r,int x,int y,int pos){
	int mid=l+r>>1;
	if(l==x&&r==y) return {t[pos].v,t[pos].c};
	if(y<=mid) return query(l,mid,x,y,t[pos].l);
	else if(x>mid) return query(mid+1,r,x,y,t[pos].r);
	pll ansl=query(l,mid,x,mid,t[pos].l),ansr=
	query(mid+1,r,mid+1,y,t[pos].r);
	return {ansl.first+ansr.first,
	ansl.second*ansr.second%mod};
}
inline ll ask(int l,int r,int k,int pos,int pos_){
	int mid=l+r>>1;
	if(l==r){
		if(k&&t[pos_].v_-t[pos].v_!=0) return 0;
		return (k?t[pos_].c_*t[pos].inv_%mod
		:t[pos_].c*t[pos].inv%mod);
	}
	int x=t[t[pos_].l].v-t[t[pos].l].v;
	if(x>=k){
		return ask(l,mid,k,t[pos].l,t[pos_].l)*
		t[t[pos_].r].c%mod*t[t[pos].r].inv%mod;
	}
	if(t[t[pos_].l].v_-t[t[pos].l].v_!=0) return 0;
	return ask(mid+1,r,k-x,t[pos].r,t[pos_].r)*
	t[t[pos_].l].c_%mod*t[t[pos].l].inv_%mod;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q,rt[0]=init(1,n);
	rt[n+1]=init(1,n);
	for(int i=1;i<=n;i++) cin>>a[i],p[i]={a[i],i};
	sort(p+1,p+n+1),p[0]={-1,0};
	for(int i=1;i<=n;i++){
		rk[++cnt]=p[i].first;
		a[p[i].second]=cnt;
	}
	for(int i=1;i<=cnt;i++){
		inv[i]=f_pow(rk[i],mod-2);
		inv_[i]=f_pow(rk[i]+1,mod-2);
	}
	for(int i=1;i<=n;i++){
		if(rk[a[i]]%2) modi(1,n,i,rk[a[i]],rt[n+1]);
		if(rk[a[i]]%2==0&&rk[a[i]]){
			rt[i]=add(1,n,a[i],rt[i-1]);
		}
		else rt[i]=rt[i-1];
		sum[i]=sum[i-1]+rk[a[i]];
	}
	while(q--){
		cin>>l>>r;
		if(sum[r]-sum[l-1]==0){
			cout<<"0\n";
			continue;
		}
		pll res=query(1,n,l,r,rt[n+1]);
		cout<<res.second*
		ask(1,n,res.first,rt[l-1],rt[r])%mod<<'\n';
	}
	return 0;
}
```

:::
