我们看到题目，肯定想到用数据结构维护。

我们考虑离线，把加边操作离线下来。

考虑到，我们如果能保证每时每刻每一个连通块中的点的编号都是连续的，那我们就可以使用线段树来维护了。我们考虑怎么构造这个。

我当时没有想到 $O(n)$ 的链表，而是想到了 $O(n\log n)$ 的启发式合并，具体的步骤如下：

在一开始时，我们把每一个点的编号都设为 1。

![](https://cdn.luogu.com.cn/upload/image_hosting/dkzdbsw5.png)

当我们把两个不同的连通块连接起来时，我们暴力修改点的数量较少的那一个连通块里的点的编号，把每一个点的编号加上另一个连通块的大小。

下面是一个例子。

![](https://cdn.luogu.com.cn/upload/image_hosting/kqhhvd83.png)

我们只需要一直这样做，把每一次加边操作做完，我们就可以得到类似于下方这张图的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/1ttbqv7w.png)

我们发现这样还是不行的，所以我们还要遍历一次连通块，做一个“加前缀”的操作，就可以得到每一个点的编号了。

![](https://cdn.luogu.com.cn/upload/image_hosting/gbgmn3y0.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/rpcpqqyy.png)

接下来就是裸的线段树模板了，不再赘述。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ciallo return
ll n,q,fa[600005],a[600005],id[600005],siz[600005],fid[600005];
ll l[600005],r[600005];
ll mp[1000005],sum[1000005];
ll tr[2200005],lazy[2200005];
ll find(ll x){
    if(fa[x]==x){
        return x;
    }
    return fa[x]=find(fa[x]);
}
void merge(ll x,ll y){
    ll xx=find(x),yy=find(y);
    if(xx!=yy){
        fa[xx]=yy;
        l[yy]=min(l[yy],l[xx]);
        r[yy]=max(r[yy],r[xx]);
    }
    return;
}
vector<ll>ve[300005];
struct nood{
    string s;
    ll x,y;
}e[600005];
void bui(ll id,ll l,ll r){
	if(l==r){
		tr[id]=a[fid[l]];
		ciallo;
	}
	ll mid=(l+r)>>1;
	bui(id*2,l,mid);
	bui(id*2+1,mid+1,r);
	tr[id]=max(tr[id*2],tr[id*2+1]);
	ciallo;
}
void push_down(ll id,ll l,ll r){
    if(l==r){
        lazy[id] = 0;
        return;
    }
	if(lazy[id]){
		ll mid=(l+r)>>1;
		lazy[id*2]+=lazy[id];
		lazy[id*2+1]+=lazy[id];
		tr[id*2]+=lazy[id];
		tr[id*2+1]+=lazy[id];
		lazy[id]=0;
	}	
	ciallo;
}
ll find(ll id,ll l,ll r,ll x,ll y){
	if(l>y||r<x){
		ciallo -1e9;
	} 
	push_down(id,l,r);
	if(x<=l&&y>=r){
		ciallo tr[id];
	}
	ll mid=(l+r)>>1;
	ll ans=-1e9;
	ans=max(find(id*2,l,mid,x,y),ans);
	ans=max(find(id*2+1,mid+1,r,x,y),ans);
	ciallo ans;
} 
void gx(ll id,ll l,ll r,ll x,ll y,ll z){
	if(l>y||r<x){
		ciallo;
	}
	push_down(id,l,r);
	if(x<=l&&y>=r){
		tr[id]+=z;
		lazy[id]=z;
		ciallo;
	}
	ll mid=(l+r)>>1;
	gx(id*2,l,mid,x,y,z);
	gx(id*2+1,mid+1,r,x,y,z);
	tr[id]=max(tr[id*2],tr[id*2+1]);
	ciallo;
}
inline int read(){
	int x=0,f=1;
    char ch=getchar();
	while(ch<'0'||ch>'9'){
        if (ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
	while(ch>='0'&&ch<='9'){
        x=x*10+ch-48;
        ch=getchar();
    }
	return x*f;
}
int main(){
    n=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
        fa[i]=i;
        id[i]=1;
        siz[i]=1;
        ve[i].push_back(i);
    }
    q=read();
    for(int i=1;i<=q;i++){
        cin>>e[i].s;
        if(e[i].s!="F3"){
            // cin>>e[i].x;
            e[i].x=read();
        }
        if(e[i].s=="U"||e[i].s=="A1"||e[i].s=="A2"){
            // cin>>e[i].y;
            e[i].y=read();
        }
        if(e[i].s=="U"){
            ll ls,lss;
            if(find(e[i].x)!=find(e[i].y)){
                if(siz[find(e[i].x)]<siz[find(e[i].y)]){
                    ls=find(e[i].x);
                    lss=find(e[i].y);
                }
                else{
                    ls=find(e[i].y);
                    lss=find(e[i].x);
                }
                for(int j:ve[ls]){
                    fa[j]=lss;
                    id[j]+=siz[lss];
                    ve[lss].push_back(j);
                }
                siz[lss]+=siz[ls];
            }
        }
    }
    ll zh=0;
    for(int i=1;i<=n;i++){
        if(!mp[find(i)]){
            mp[find(i)]=1;
            sum[find(i)]=zh;
            zh+=siz[find(i)];
        }
    }
    for(int i=1;i<=n;i++){
        id[i]+=sum[find(i)];
    }
    for(int i=0;i<=n*4+1;i++){
        tr[i]=-1e9;
    }
    for(int i=1;i<=n;i++){
        fid[id[i]]=i;
        // cout<<id[i]<<" ";
    }
    // cout<<"\n";
    bui(1,1,n);
    for(int i=1;i<=n;i++){
        fa[i]=i;
        l[i]=r[i]=i;
    }
    for(int i=1;i<=q;i++){
        if(e[i].s=="U"){
            merge(id[e[i].x],id[e[i].y]);
        }
        if(e[i].s=="A1"){
            // cout<<id[e[i].x]<<"->"<<id[e[i].x]<<"+"<<e[i].y<<"\n";
            gx(1,1,n,id[e[i].x],id[e[i].x],e[i].y);
        }
        if(e[i].s=="A2"){
            // cout<<l[find(id[e[i].x])]<<"->"<<r[find(id[e[i].x])]<<"+"<<e[i].y<<"\n";
            gx(1,1,n,l[find(id[e[i].x])],r[find(id[e[i].x])],e[i].y);
        }
        if(e[i].s=="A3"){
            // cout<<1<<"->"<<n<<"+"<<e[i].x<<"\n";
            gx(1,1,n,1,n,e[i].x);
        }
        if(e[i].s=="F1"){
            // cout<<"find"<<id[e[i].x]<<"->"<<id[e[i].x]<<"\n";
            printf("%d\n",find(1,1,n,id[e[i].x],id[e[i].x]));
        }
        if(e[i].s=="F2"){
            // cout<<"find"<<l[find(id[e[i].x])]<<"->"<<r[find(id[e[i].x])]<<"\n";
            printf("%d\n",find(1,1,n,l[find(id[e[i].x])],r[find(id[e[i].x])]));
        }
        if(e[i].s=="F3"){
            // cout<<"find"<<1<<"->"<<n<<"\n";
            printf("%d\n",find(1,1,n,1,n));
            // cout<<find(1,1,n,1,n)<<"\n";
        }
    }
    // cout<<"time:"<<(double)((double)clock()-(double)c)/(double)CLOCKS_PER_SEC;
}

```
