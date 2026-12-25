# Solution

考虑树的特殊性质。此时问题转换为，有 $m$ 个区间和 $m$ 个点，每个区间分别对应区间内的一个点，要求对应点互不相同。考虑 **贪心**，使用对应点去匹配区间。具体地，从小到大枚举对应点，每次选择包含它且尚未被匹配的 $r$ 最小的区间。正确性显然。

考虑拓展到图上，问题在于非树边和树边之间存在偏序关系。注意到被覆盖的树边边权必须严格小于非树边 $r$，因此可以将树边 $r$ 放缩为非树边 $r-1$。同理，将非树边 $l$ 放缩为被覆盖的树边 $l_{\max}+1$。根据上方的贪心策略，容易发现树边与非树边之间的限制就自动满足了，用树情况的同样做法构造即可。

考虑如何更新非树边 $l$ 与树边 $r$。前者在树上维护树边 $l$ 最大值的倍增数组即可。后者考虑差分，在非树边端点处将 $r$ 插入 set，在 LCA 处删除，启发式合并维护 set 即可。

时间复杂度 $O(n\log^2 n)$。

# Code

```c++
#include <bits/stdc++.h>
using namespace std;

namespace FastIO {
    #define IOSIZE 1000000
    char ibuf[IOSIZE]; char *p1=ibuf,*p2=ibuf;
    #define getchar() ((p1==p2)&&(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?EOF:(*p1++))
    inline int read() {
        int ans=0; char ch='l';
        while(ch<'0'||ch>'9') ch=getchar();
        while(ch>='0'&&ch<='9') ans=(ans<<3)+(ans<<1)+ch-'0',ch=getchar();
        return ans;
    }
}
using namespace FastIO;

char BEGIN;
namespace Cherry {
    const int N=5e5+5;
    const int INF=1e9;
    int T,n,m;
    int d[N],ft[N],f[N][20],g[N][20],ans[N];
    vector<int> in[N],out[N];
    multiset<int> st[N];

    struct edge {
        int x,y,l,r,id;
    }ed[N],a[N];
    bool operator < (edge a,edge b) { return a.r>b.r||(a.r==b.r&&a.id>b.id); }
    bool cmp(edge a,edge b) { return a.l<b.l; }
    priority_queue<edge> q;

    struct stu {
        int y,z,nextt;
    }e[2*N];
    int tot;
    int elast[N];
    void add(int x,int y,int z) {
        e[++tot].y=y;
        e[tot].z=z;
        e[tot].nextt=elast[x];
        elast[x]=tot;
    }
    void dfs(int x,int fa) {
        d[x]=d[fa]+1;
        f[x][0]=fa,g[x][0]=ed[ft[x]].l;
        for(int i=1;i<=18;i++) {
            f[x][i]=f[f[x][i-1]][i-1];
            g[x][i]=max(g[x][i-1],g[f[x][i-1]][i-1]);
        }
        for(int i=elast[x];i;i=e[i].nextt) {
            int y=e[i].y;
            if(y==fa) continue;
            ft[y]=e[i].z;
            dfs(y,x);
        }
    }
    int find_lca(int x,int y) {
        if(d[x]<d[y]) swap(x,y);
        for(int i=18;i>=0;i--) if(d[f[x][i]]>=d[y]) x=f[x][i];
        if(x==y) return x;
        for(int i=18;i>=0;i--) if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];
        return f[x][0];
    }
    int getmx(int x,int d) {
        int mx=0;
        for(int i=18;i>=0;i--) if(d>=(1<<i)) mx=max(mx,g[x][i]),x=f[x][i],d-=(1<<i);
        return mx;
    }
    void dfs2(int x,int fa) {
        st[x].clear();
        for(int i=elast[x];i;i=e[i].nextt) {
            int y=e[i].y;
            if(y==fa) continue;
            dfs2(y,x);
            if(st[x].size()<st[y].size()) swap(st[x],st[y]);
            for(auto p:st[y]) st[x].insert(p);
        }
        for(auto p:in[x]) st[x].insert(p);
        for(auto p:out[x]) st[x].erase(st[x].find(p)),st[x].erase(st[x].find(p));
        if(!st[x].empty()) ed[ft[x]].r=min(ed[ft[x]].r,*st[x].begin());
    }

    int main() {
        T=read();
        while(T--) {
            n=read(),m=read();
            for(int i=1;i<=m;i++) ed[i].x=read(),ed[i].y=read(),ed[i].l=read(),ed[i].r=read(),ed[i].id=i;
            tot=0;
            for(int i=1;i<=n;i++) elast[i]=0;
            for(int i=1;i<n;i++) add(ed[i].x,ed[i].y,i),add(ed[i].y,ed[i].x,i);
            dfs(1,0);
            
            for(int i=1;i<=n;i++) in[i].clear(),out[i].clear();
            for(int i=n;i<=m;i++) { // 更新非树边
                int x=ed[i].x,y=ed[i].y,lca=find_lca(x,y);
                int mx=max(getmx(x,d[x]-d[lca]),getmx(y,d[y]-d[lca]));
                ed[i].l=max(ed[i].l,mx+1);
                in[x].push_back(ed[i].r-1),in[y].push_back(ed[i].r-1);
                out[lca].push_back(ed[i].r-1);
            }
            dfs2(1,0); // 更新树边
            
            for(int i=1;i<=m;i++) a[i]=ed[i];
            sort(a+1,a+1+m,cmp);
            bool flag=0;
            while(!q.empty()) q.pop();
            for(int i=1,j=1;i<=m;i++) {
                while(j<=m&&a[j].l<=i) q.push(a[j++]);
                if(q.empty()||q.top().r<i) { flag=1; break; }
                ans[q.top().id]=i,q.pop();
            }
            if(flag) printf("NO\n");
            else {
                printf("YES\n");
                for(int i=1;i<=m;i++) printf("%d ",ans[i]);
                printf("\n");
            }
        }

        return 0;
    }
}
char END;

int main() {
    // freopen("mst.in","r",stdin);
    // freopen("mst.out","w",stdout);
    clock_t begin=clock();
    Cherry::main();
    clock_t end=clock();
    fprintf(stderr,"Time: %.3lf/Limit s\n",(end-begin)/1000.0);
    fprintf(stderr,"Memory: %.3lf/Limit MB\n",abs(&BEGIN-&END)/1024.0/1024.0);

    return 0;
}
```
