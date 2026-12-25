本文章提供一个 AC 自动机做法。

不妨假设没有 $64\text{MB}$ 的空间限制，那么有一个做法：

先把所有子串加入到 AC 自动机里，建出他们的 fail 树。

遍历 Trie，对于当前节点 $now$，对 $now$ 及其 fail 树上的祖先执行 $+1$。（是祖先意味着被遍历到了）。

然而这道题目有一个额外限制：匹配完成之后即刻退出。

对于这个限制，开一个懒标记数组，表示在串 $S$ 中走到第 $i$ 个位置时要删除的前缀。注意对于一个串 $s_i$，它的所有前缀的左端点是相同的，但是右端点是不同的。而这个数组下标恰好存的是右端点。

所以问题变成了这个：给定一颗树，动态的删除节点，或者执行 $u$ 到根节点全部 $+1$（已经被删除的节点不执行操作）。

这个很好维护。只需要用个 dfn 序即可，用树状数组维护。

好了，这道题目基本上已经做完了，但是兴冲冲的写了一发交上去，发现 `MLE`。

**空间限制是 $64\text{MB}$。**

但是不要紧。AC 自动机没有假。对询问进行分块，只需要当串长度达到 $10^5$ 级别的时候清空之前的 AC 自动机，并建立新的。

现在还有一个问题，如果这个串本身长度 $>10^5$ 该怎么办？

这种情况你写个哈希 + 二分就行了。但是我实测了根本不存在 $>10^5$ 的串。

复杂度 $O(n\times\frac{\sum|s_i|}{B}\times \log_{2}{\sum |s_i|}+|\Sigma|\times\sum |s_i|)$，其中 $B=10^5$。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define hh(i,a,b) for(int i=a;i<=b;++i)
#define hp(i,a,b) for(int i=a;i>=b;--i)
#define lop(i,n) hp(i,n,1)
#define reb(i,n) hh(i,0,n-1)
#define rep(i,n) for(int i=1;i<=n;++i)
#define FILEIN(s) freopen(s".in","r",stdin)
#define FILE(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
#define pb push_back
#define pii pair<int,int>
#define X first
#define Y second
#define eb emplace_back
using namespace std;
double Time(){
    return 1.*clock()/CLOCKS_PER_SEC;
}
void cmax(int&a,int b){
    if(a<b)a=b;
}
void cmin(int32_t&a,int32_t b){
    if(a>b)a=b;
}
const int N=5e5+7,M=5e4+7,mod=1e9+7,MX=5e5;
int32_t tr[N][10],tot=1,fail[N];
int c[N];
ll ans[M];
int32_t dfn[N],tp,sz[N],pos[M],wtf[N],n,m;
vector<int32_t>G[N];
vector<pair<int32_t,int32_t>>upd[100000+5];
string s[M],S;
void add(int x,int a){
    while(x<=tp)c[x]+=a,x+=x&-x;
}
int sum(int x){
    int s=0;
    while(x)s+=c[x],x-=x&-x;
    return s;
}
void dfs(int u){
    sz[u]=1;dfn[u]=++tp;
    for(int v:G[u]){
        dfs(v);sz[u]+=sz[v];
        if(wtf[v]){
            if(!wtf[u])wtf[u]=wtf[v];
            else cmin(wtf[u],wtf[v]);
        }
    }
}
void insert(string&s){
    int p=1;
    for(char c:s){
        int32_t op=c-'0';
        if(!tr[p][op])tr[p][op]=++tot;
        p=tr[p][op];//ed[p]++;
    }
}
void bro(int id){
    int p=1;
    for(char c:s[id]){
        int32_t op=c-'0';
        p=tr[p][op];
    }
    pos[id]=wtf[p];
}
void build(){
    queue<int>q;q.push(1);
    reb(i,10)tr[0][i]=1;
    while(q.size()){
        int u=q.front();q.pop();
        int fl=fail[u];
        G[fl].pb(u);
        reb(i,10){
            int v=tr[u][i];
            if(!v){tr[u][i]=tr[fl][i];continue;}
            fail[v]=tr[fl][i];q.push(v);
        }
    }
}
void calc(int id,int node){
	ans[id]+=sum(dfn[node]+sz[node]-1)-sum(dfn[node]-1);
    // for(char c:s[id]){
    //     int32_t op=c-'0';
    //     if(!tr[p][op])tr[p][op]=++tot;
    //     p=tr[p][op];
    //     ans[id]+=sum(dfn[p]+sz[p]-1)-sum(dfn[p]-1);
    // }
}
void calc(int id){
	int p=1;
    for(char c:s[id]){
        int32_t op=c-'0';
        if(!tr[p][op])tr[p][op]=++tot;
        p=tr[p][op];
        ans[id]+=sum(dfn[p]+sz[p]-1)-sum(dfn[p]-1);
    }
}
void IST(int id,int ed){
    int p=1;
	for(char c:s[id]){
		int32_t nw=c-'0';
		p=tr[p][nw];
		upd[ed].eb(id,p);
		++ed;
	}
}
/*
const int MAXL=1e6+7;
int32_t Pow[MAXL],H[MAXL];
int32_t HS[(int)1e5+5];
int getH(int l,int len){
	int tmp=H[l]-1ll*Pow[len]*H[l+len]%mod;
	if(tmp<0)tmp+=mod;
	return tmp;
}
int getHS(int l,int len){
	int tmp=HS[l]-1ll*Pow[len]*HS[l+len]%mod;
	if(tmp<0)tmp+=mod;
	return tmp;
}
int bro(int l,int r,int mxl){
	int L=1,R=min(r-l+1,mxl),ans=0;
	while(L<=R){
		int mid=(L+R)>>1;
		if(getHS(l,mid)==getH(1,mid))L=mid+1,ans=mid;
		else R=mid-1;
	}
	// cout<<"EQAUL "<<l<<"~"<<l+ans-1<<"\n";
	return ans+1;
}
void calc_(int id){
	int l=s[id].size();s[id]=' '+s[id];
	H[l+1]=0;
	lop(i,l)H[i]=(1ll*H[i+1]*10+s[id][i]-'0')%mod;
	rep(i,n){
		if(i+l-1<=n&&H[1]==getHS(i,l)){
			ans[id]+=l;break;
		}
		ans[id]+=bro(i,n,l);
	}
}*/
void lol(vector<int>&td){
	int now=1;
	for(int i:td)
		insert(s[i]);
    build();
    rep(i,n){
        now=tr[now][S[i]-'0'];
        if(!wtf[now]){
            wtf[now]=i;
        }
    }
	dfs(1);
	for(int i:td){
        bro(i);
        if(pos[i])
        IST(i,pos[i]-s[i].size()+1);
    }
    now=1;
    rep(i,n){
        now=tr[now][S[i]-'0'];
        add(dfn[now],1);
        for(auto[id,node]:upd[i])
        calc(id,node);
    }
	for(int i:td){
		if(!pos[i])calc(i);
	}
	for(int i:td){
		if(pos[i])ans[i]+=pos[i]-s[i].size();else ans[i]+=n;
		// if(i==1)cout<<"%"<<ans[i]<<"\n";
	}
	tp=0;
	rep(i,tot)c[i]=0,G[i].clear(),
	fail[i]=0,wtf[i]=0;
	rep(i,tot)reb(j,10)tr[i][j]=0;
	rep(i,n)upd[i].clear();
	tot=1;
}
int solve(){
    cin>>n>>S>>m;S=' '+S;
	// Pow[0]=1;
	// rep(i,MAXL-7)Pow[i]=1ll*Pow[i-1]*10%mod;
	// lop(i,n)HS[i]=(1ll*HS[i+1]*10+S[i]-'0')%mod;
    rep(i,m){
		cin>>s[i];
		if(s[i].size()>MX){
			// calc_(i);
			continue;
		}
	}
    vector<int>now;
	int len=0;
	rep(i,m){
		if(s[i].size()>MX)continue;
		len+=s[i].size();now.pb(i);
		if(len>=MX){
			// cout<<"WK"<<' '<<len<<"\n";
			lol(now);now.clear();len=0;
		}
	}
	if(len)lol(now);
    rep(i,m)cout<<ans[i]<<"\n";
    return 0;
}
main(){
    // FILE("txt");
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    int T=1;
    // cin>>T;
    while(T--)solve();
    // cerr << Time() << "\n";
    return 0;
}
```
:::
