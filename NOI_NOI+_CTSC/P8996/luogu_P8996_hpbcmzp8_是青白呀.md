一个基础的观察是，我们把 $x$ 从后面某个位置移动到前面来的时候，$x$ 之后满足所有值都 $<x$ 的连续段会跟随一起移动。于是我们可以把前后两个部分（以 $\frac n2$ 为界）分别按照前缀最大值分成两段。取出两段的前缀最大值，设为 $L_1,L_2,\dots,L_x$ 和 $R_1,R_2,\dots,R_y$，则一次归并结束后，这些值会变得有序，且段内元素的相对位置关系不变。

进一步地，若把整个序列的前缀最大值取出来，其序列应当是整个 $L$ 和 $R$ 的一段后缀的拼合。若 $R_1>L_x$，则原序列此后都不再变化；否则原来不是整个序列前缀最大值的 $R_1,R_2,\dots,R_z$ 会变为新序列的前缀最大值。也就是说每次变化后序列的前缀最大值至少增加 $1$ 个，故至多有 $n$ 次有效变化。

考虑维护前缀最大值引导的段。由于每次操作结束后所有 $L$ 和 $R$ 会变得有序，不妨考虑使用权值线段树维护每个值是否是 $L,R$ 中的值，若是，同时维护对应段的长度。由于仅有跨越 $\frac n2$ 的段有可能被切开，形成 $R$ 的一部分前缀，且段内相对位置关系不变，不妨预处理处 $len_i$ 表示从在**初始序列中** $i$ 及其之后的值不超过 $i$ 的连续段长度，则每次可以二分到会被切割的段，依次在该段中利用 $len$ 数组和当前段的长度往后跳，求出此次新增的 $R_1,R_2,\dots,R_z$ 的值及对应段长，并在线段树上做对应更新。对于询问可以离线之后按照 $t$ 排序，同样二分到对应段来解决。由于总增加的段数不超过 $n$ 个，故总复杂度为 $O((n+q)\log n)$。

细节较多，需要注意：

- $len$ 数组仅代表**初始状态下**的情况，后续计算每个值开始的段长时，我们只能保证一个段内的元素投射到初始状态下是连续的，而没有保证 $len$ 的长度一直完成没被切开，因此实际段长应当是 $len$ 和当前段对应后缀长度的较小值。

更多细节见代码。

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
#define double long double
#define qingbai 666
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=2e5+5,M=1e6+5,S=(1<<15)+5,inf=(ll)1e18+7,mo=998244353;
const double eps=1e-8;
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
int n,m,a[N],pos[N],len[N],ans[M];
struct query{
    int id,x;
};
vector<query>q[N];
struct seg{
    int t[4*N];
    void pushup(int x){
        t[x]=t[ls(x)]+t[rs(x)];
    }
    void modify(int x,int le,int ri,int p,int v){
        if(le==ri){
            t[x]=v;
            return;
        }
        int mid=(le+ri)>>1;
        if(p<=mid)modify(ls(x),le,mid,p,v);
        else modify(rs(x),mid+1,ri,p,v);
        pushup(x);
    }
    pii query(int x,int le,int ri,int v){
        if(le==ri)return mp(0,le);
        int mid=(le+ri)>>1;
        pii res;
        if(t[ls(x)]<v)res=query(rs(x),mid+1,ri,v-t[ls(x)]),res.fir+=t[ls(x)];
        else res=query(ls(x),le,mid,v);
        return res;
    }
    int queryv(int x,int le,int ri,int p){
        if(le==ri)return t[x];
        int mid=(le+ri)>>1;
        if(p<=mid)return queryv(ls(x),le,mid,p);
        else return queryv(rs(x),mid+1,ri,p);
    }
}T;
void update(int firp,int nwv,int upp){
    if(firp>upp)return;
    int npos=pos[nwv];
    T.modify(1,1,n,nwv,min(len[npos],upp-firp+1));
    update(firp+len[npos],a[npos+len[npos]],upp);
}
void trans(){
    pii res=T.query(1,1,n,n/2+1);
    if(res.fir==n/2)return;
    int nwl=T.queryv(1,1,n,res.sec);
    T.modify(1,1,n,res.sec,n/2-res.fir);
    update(n/2+1,a[pos[res.sec]+n/2-res.fir],res.fir+nwl);
}
signed main(){
    read(n),read(m);
    rep(i,1,n)
        read(a[i]),pos[a[i]]=i;
    rep(i,1,m){
        int t,x;
        read(t),read(x),t=min(t,n);
        if(t==0)ans[i]=a[x];
        else q[t].push_back((query){i,x});
    }
    stack<int>stk;
    rep(i,1,n){
        while(!stk.empty()&&a[stk.top()]<a[i])
            len[stk.top()]=i-stk.top(),stk.pop();
        stk.push(i);
    }
    while(!stk.empty())
        len[stk.top()]=n-stk.top()+1,stk.pop();
    int x=1;
    while(x<=n){
        T.modify(1,1,n,a[x],len[x]);
        x+=len[x];
    }
    rep(i,1,n){
        trans();
        for(auto j:q[i]){
            pii res=T.query(1,1,n,j.x);
            int firp=res.fir+1,firv=res.sec;
            ans[j.id]=a[pos[firv]+j.x-firp];
        }
    }
    rep(i,1,m)
        printf("%lld\n",ans[i]);
    return 0;
}
```
