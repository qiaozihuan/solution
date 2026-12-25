关于答案的结论，各篇题解中都讲得很好了，在此不多赘述。  
这里主要想说一下线段树关于 $0$ 的处理  
本人一开始没看到可以有 $0$，线段树中只维护了对答案的贡献而没有维护区间积，结果 WA on hack。  
对 $0$ 的处理，可以不在线段树中维护区间积，而用另一种方法（如树状数组上二分）维护序列中最左 $0$ 的位置。  
如果把数修改成 $0$，不改动序列（避免求 $0$ 的逆元）；而在查询时只查最左边 $0$ 左侧的贡献，这样不会错。  
再说一点细节：如果一开始有 $0$，把 $0$ 的位置赋值成一个非零数，否则再改那个位置会出现 $0$ 的逆元。（不会出错，因为查询时统计不到 $0$ 以后）  
应该还是比维护区间积好写一点  
Code（蒟蒻不爱空格并且压了几行，见谅）：
```cpp
#include<iostream>
using namespace std;
const int maxn=101000,mod=1000000007;
int n,q,pl,nm,a[maxn];unsigned mul[maxn];long long qzh[maxn];
long long pw(long long bs,int pr){
	if(pr==0)return 1;if(pr==1)return bs;
	long long tt=pw(bs,pr>>1);
	if(pr&1)return tt*tt%mod*bs%mod;
	return tt*tt%mod;
}//快速幂
long long inv(int xx){return pw(xx,mod-2);}//逆元
struct node{
	int l,r;long long sum,lazy;
}smt[maxn<<2];
#define ll smt[now].l
#define rr smt[now].r
#define mid (ll+rr>>1)
#define ss smt[now].sum
#define lz smt[now].lazy
#define lson smt[now<<1]
#define rson smt[now<<1^1]
//不至于太难理解吧
void pushup(int now){
	ss=(lson.sum+rson.sum)%mod;
}
void pushdown(int now){
    lson.sum=lson.sum*lz%mod,
    lson.lazy=lson.lazy*lz%mod;
    rson.sum=rson.sum*lz%mod,
    rson.lazy=rson.lazy*lz%mod;
	lz=1;
}
void build(int now){
	lz=1;
	if(ll==rr){
		ss=qzh[ll]*mul[ll]%mod;return;
	}
	lson.l=ll,rson.r=rr,lson.r=mid,rson.l=mid+1;
	build(now<<1);build(now<<1^1);pushup(now);
}
void change(int now,int l,int r,int delta){
	if(ll==l&&rr==r){
		ss=ss*delta%mod,lz=lz*delta%mod;return;
	}
	pushdown(now);
	if(l<=mid)change(now<<1,l,min(r,mid),delta);
	if(r>mid)change(now<<1^1,max(l,mid+1),r,delta);
	pushup(now);
}
int query(int now,int l,int r){
	if(l>r)return 0;
	if(ll==l&&rr==r)return ss;
	pushdown(now);
	int ans=0;
	if(l<=mid)ans+=query(now<<1,l,min(mid,r));
	if(r>mid)ans+=query(now<<1^1,max(mid+1,l),r);
	return ans%mod;
}
//本篇题解重点如下
int zer[maxn],t[2*maxn];
//zer存每个位置是否是0，t作为树状数组存区间非0数的个数
void cc(int pl,int del){
	for(int i=pl;i<=n;i+=i&-i)t[i]+=del;
}//修改1的个数
int lmz(){
	int ans=0;
	for(int i=16;i>=0;i--)if(t[ans+(1<<i)]==1<<i)ans+=1<<i;//1的个数等于区间长度说明这一段没有0
	return ans;
}//查询前多少个数非零
int main(){
	cin>>n>>q;
	mul[n]=1,mul[n-1]=2;
    for(int i=n-2;i>=1;i--)mul[i]=mul[i+1]*3%mod;
	qzh[0]=1;
    for(int i=1;i<=n;i++){
		cin>>a[i],zer[i]=!a[i],cc(i,!zer[i]);
		a[i]=max(a[i],(int)!a[i]);
        qzh[i]=qzh[i-1]*a[i]%mod;
	}
	smt[1]={1,n,1,1};build(1);
	for(int i=1;i<=q;i++){
		cin>>pl>>nm;
		if(nm==0){
            if(!zer[pl])cc(pl,-1),zer[pl]=1;
            //把非0改成0
        }
  		else{
            if(zer[pl])cc(pl,1),zer[pl]=0;
            //把0改成非0
            change(1,pl,n,nm*inv(a[pl])%mod);a[pl]=nm;
        }
		cout<<query(1,1,lmz())<<"\n";
	}
	return 0;
}
```
