比较简单的回滚题。

---

考虑上回滚莫队。

并查集维护加边，存当前已有答案和每个连通块的和，新连通两个连通块那么贡献为左右两个连通块和的乘积。

然后没然后了啊。

并查集用带撤的做到 $O(n\sqrt n\log n)$，带时间戳的做到 $O(n\sqrt n\alpha)$。

官解底下评论据说有纯正根号做法，我不会啊有没有人教教。反正我就是个破水题解的。

数据范围放带撤的过那我就写带撤的了，封装好了不用白不用。

取模的时候一定要取模。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define N 100000
#define kuai 450
using namespace std;
int qpow(int a,int b=mod-2){
    int ans=1;
    while(b){
        if(b&1)ans=ans*a%mod;
        b>>=1;
        a=a*a%mod;
    }
    return ans;
}
int A[N+5];
struct udsu{
    int fa[N+5];
    int siz[N+5];
    int sum[N+5];
    int ret;
    struct fish{
        int x,fa;
    };
    stack<fish>st;
    void init(){
        for(int i=1;i<=N;i++)
        fa[i]=i,siz[i]=1,sum[i]=A[i];
        st=stack<fish>();
        ret=0;
    }
    udsu(){init();}
    int find(int x){
        while(x!=fa[x])x=fa[x];
        return x;
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y){
            st.push({-1,-1});
            return;
        }
        if(siz[x]<siz[y])swap(x,y);
        st.push({y,x});
        siz[x]+=siz[y];
        ret+=sum[x]*sum[y]%mod;
        ret%=mod;
        sum[x]+=sum[y];
        sum[x]%=mod;
        fa[y]=x;
    }
    bool undo(){
        if(st.empty())return 0;
        if(st.top().x==-1){
            st.pop();
            return 1;
        }
        fish flc=st.top();
        siz[flc.fa]-=siz[flc.x];
        sum[flc.fa]-=sum[flc.x];
        sum[flc.fa]+=mod;
        sum[flc.fa]%=mod;
        ret-=sum[flc.fa]*sum[flc.x]%mod;
        ret%=mod;
        ret+=mod;
        ret%=mod;
        fa[flc.x]=flc.x;
        st.pop();
        return 1;
    }
    bool undo(int t){
        while(t--)
        if(!undo()){
            return 0;
        }
        return 1;
    }
    bool is(int x,int y){
        return find(x)==find(y);
    }
    void clear(){
        if(st.size()<N)while(undo());
        else init();
    }
}dsu;
struct fish{
    int u,v;
}a[(N<<1)+5];
struct que{
    int l,r,id;
};
bool cmp(que x,que y){
    return x.r<y.r;
}
vector<que>q[kuai];
int ans[N+5];
signed main(){
    int n,m,Q;
    cin>>n>>m>>Q;
    for(int i=1;i<=n;i++)
    cin>>A[i];
    dsu.init();
    for(int i=1;i<=m;i++)
    cin>>a[i].u>>a[i].v;
    for(int i=1;i<=Q;i++){
        int l,r;
        cin>>l>>r;
        if(r-l+1<=kuai){
            dsu.clear();
            for(int j=l;j<=r;j++)
            dsu.merge(a[j].u,a[j].v);
            ans[i]=dsu.ret*qpow(n*(n-1)/2%mod)%mod;
            continue;
        }
        q[l/kuai].push_back({l,r,i});
    }
    for(int i=0;i<m/kuai;i++){
        sort(q[i].begin(),q[i].end(),cmp);
        int L=i*kuai+kuai;
        int r=L-1;
        dsu.clear();
        for(que j:q[i]){
            while(r<j.r)
            r++,dsu.merge(a[r].u,a[r].v);
            int l=L;
            while(l>j.l)
            l--,dsu.merge(a[l].u,a[l].v);
            ans[j.id]=dsu.ret*qpow(n*(n-1)/2%mod)%mod;
            dsu.undo(L-l);
        }
    }
    for(int i=1;i<=Q;i++)
    cout<<ans[i]<<'\n';
    return 0;
}
// 看似害羞地红着脸的橙发女孩。
// 不知为何自豪地挺起胸脯的樱发女孩。
// 感觉似乎在寻开心地看着这边的紫发女孩。

//「对……对不起，我迟到了！缇亚忒上等相当兵来报到了！」

// 闯进房里的，是个依旧和另外三人属于同年龄层，有着青草色头发的女孩子。
// 她大概是全力跑过来的，脸色通红，上气不接下气。
```
