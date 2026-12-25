首先的转化是：原问题等价于，每次询问执行尽可能少的单点减 $D$ 的操作，不能减到负数，使得区间 $[L_j,R_j]$ 内的值单调不降。求最小操作次数。

对于一个固定的左端点 $l$，不难发现答案随着 $r$ 的增大而不降，且 $r$ 总是基于 $r-1$ 的情况下继续操作，故可以考虑离线后扫描右端点。

对于新加入的一个右端点 $r$，我们考虑从后往前遍历每个位置，对不合法的位置，减到恰好满足条件就停止。显然这样是最优的。若一个位置被减到了负数，则这个位置及它之前的所有位置都无解。此时可以得到一个 $O(n^2)$ 的算法。

一个重要的观察是：对于相邻的两个位置 $x,x+1$，若 $x$ 被操作过，则最终结果一定有 $C_{x+1}-C_{x}<D$。此时，若 $x$ 需要被操作 $y$ 次，则 $x-1$ 也要被操作 $y$ 次，即此后两者操作同步。

考虑合并操作同步的位置。具体地，我们用并查集维护所有操作同步的区间，对于当前轮已被操作的区间 $[x,r]$ 和未被操作的区间 $[l,x-1]$，先判断 $x$ 和 $x-1$ 之间是否合法。若合法，则区间 $[l,x-1]$ 及其之前的所有区间都不用操作，直接结束该轮；否则对区间 $[l,x-1]$ 进行贪心操作，并将两区间合并，然后继续判断下一个区间是否合法即可。注意到每一次区间操作都会合并两个区间，因此区间操作的次数不超过 $n-1$ 次，复杂度是可以接受的。

因此，对于每次新加进来的位置，都进行上述调整，即可构造出一个合法的序列。对于左端点在 $l$ 的一个查询，先判断 $l$ 处的值是否非负，若非负，则求出当前 $[l,r]$ 的区间和即可求得答案。总时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long 
using namespace std;
typedef long long ll;
const int N=3e5+5,M=105,inf=1e9+7,mo=998244353;
void read(int &p){
	int x=0,w=1;
	char ch=0;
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
int n,d,a[N],m,suma[N];
vector<pii>q[N];
int ans[N];
struct seg{
	int t[4*N],tag[4*N];
	void pushup(int x){
		t[x]=t[ls(x)]+t[rs(x)];
	}
	void pushdown(int x,int le,int ri){
		int mid=(le+ri)>>1;
		tag[ls(x)]+=tag[x],tag[rs(x)]+=tag[x];
	    t[ls(x)]+=(mid-le+1)*tag[x];
	    t[rs(x)]+=(ri-mid)*tag[x];
	    tag[x]=0;
	}
	void modify(int x,int le,int ri,int ql,int qr,int v){
		if(ql<=le&&qr>=ri){
			t[x]+=v*(ri-le+1),tag[x]+=v;
			return;
		}
		pushdown(x,le,ri);
		int mid=(le+ri)>>1;
		if(ql<=mid)modify(ls(x),le,mid,ql,qr,v);
		if(qr>mid)modify(rs(x),mid+1,ri,ql,qr,v);
		pushup(x);
	}
	int query(int x,int le,int ri,int ql,int qr){
		if(ql<=le&&qr>=ri)return t[x];
		pushdown(x,le,ri);
		int mid=(le+ri)>>1,res=0;
		if(ql<=mid)res+=query(ls(x),le,mid,ql,qr);
		if(qr>mid)res+=query(rs(x),mid+1,ri,ql,qr);
		return res;
	}
}T;
struct bcj{
	int fa[N];
	void init(){
		rep(i,1,n)
		    fa[i]=i;
	}
	int find(int x){
		if(x==fa[x])return fa[x];
		return fa[x]=find(fa[x]);
	}
	void merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return;
		if(x>y)swap(x,y);
		fa[y]=x;
	}
}B;
signed main(){
	read(n),read(d);
	rep(i,1,n)
	    read(a[i]),suma[i]=suma[i-1]+a[i];
	read(m);
	rep(i,1,m){
		int x,y;
		read(x),read(y);
		q[y].push_back(mp(x,i));
    }
    B.init();
    rep(i,1,n){
    	T.modify(1,1,n,i,i,a[i]);
    	int x=i-1;
    	while(x){
    		int nwv=T.query(1,1,n,x,x),nxtv=T.query(1,1,n,x+1,x+1);
    		if(nwv<=nxtv)break;
    		int tms=(nwv-nxtv-1)/d+1;
    		T.modify(1,1,n,B.find(x),x,-tms*d);
    		B.merge(x,x+1);
    		x=B.find(x)-1;
    	}
    	for(auto j:q[i]){
    		if(T.query(1,1,n,j.fir,j.fir)<0){
    			ans[j.sec]=-1;
    			continue;
    		}
    		ans[j.sec]=(suma[i]-suma[j.fir-1]-T.query(1,1,n,j.fir,i))/d;
    	}
    }
    rep(i,1,m)
        printf("%lld\n",ans[i]);
    return 0;
}
```
