省流：前半部分复读 @the___ 题解，但空间可以优化到线性。

考虑整体二分。设 $dep=mid$ 的点为关键点，则每个点会对应到唯一一个关键点。扫描线 $r$，对每个关键点维护合法的最大 $l$。这样能做到 $O(n+q)$ 回答询问，其中 $q$ 为该层的询问数。

显然不能一直做下去。设阈值 $B$，当 $dep\in [l,r]$ 的点数和 $\le B$ 时停止。则上层复杂度是 $O(\frac{n^2}{B}+q\log(\frac nB))$。尝试设计出 $O(?\times B)$ 的做法，这样便能平衡出根号。现在令所有 $dep\in [l,r]$ 的点均为关键点。考虑每个询问，对每个关键点维护出子树内有多少点 $\in [l_i,r_i]$。每个询问只用求出 $dep=r$ 的信息再往上合并即可。直接扫描线可以做到 $O(n+qB)$ 时间，$O(qB)$ 空间。取 $B=\frac{n}{\sqrt q}$ 可以做到 $O(n\sqrt{q}+q\log q)$ 时间，$O(n\sqrt q)$ 空间。

尝试优化空间。令 $idx_u$ 为 $u$ 的**最深关键点**祖先。则只需先求出子树内所有 $idx=u$ 的位置的贡献，再 push_up 即可。问题即为查询 $[l_i,r_i]$ 的区间和。考虑以 $B$ 为块长分块，整块的贡献可以 $O(n+B\times \frac nB)=O(n)$ 预处理，散块则暴力更新所有 $idx_u$。时间复杂度不变，空间复杂度优化为 $O(n+q)$。

aigc 的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=100005;
const int G=4*N;

int n,q,w,B;
int head[N],to[N<<1],nxt[N<<1],ecnt;
int fa[N],dep[N],dfn[N][2],ord[N],tim,mxdep;
int dhead[N],dnxt[N],fc[N];
int it[N],stk[N];

int qx[N],qx1[N],qx2[N];
int co[N],idx[N],rid[N],val[N],ans[N];
int g[G],stride;

int occHead[N],occTail[N],occCnt[N],nxtSame[N];
pair<int,int> qz[N];

void add(int u,int v){
    to[++ecnt]=v;
    nxt[ecnt]=head[u];
    head[u]=ecnt;
}

void dfs(){
    int top=1;
    stk[1]=1;
    dep[1]=1;

    while(top){
        int u=stk[top];

        if(!dfn[u][0]){
            dfn[u][0]=++tim;
            ord[tim]=u;
            fc[dep[u]]++;

            dnxt[u]=dhead[dep[u]];
            dhead[dep[u]]=u;

            mxdep=max(mxdep,dep[u]);
            it[u]=head[u];
        }

        int &e=it[u];
        while(e && to[e]==fa[u])
            e=nxt[e];

        if(e){
            int v=to[e];
            e=nxt[e];

            fa[v]=u;
            dep[v]=dep[u]+1;
            stk[++top]=v;
        }
        else{
            dfn[u][1]=tim;
            top--;
        }
    }
}

bool cmp(int x,int y){
    return qz[x].second<qz[y].second;
}

void solve(int l,int r,int fl,int fr){
    if(fl>fr)
        return;

    if(l==r){
        for(int i=fl;i<=fr;i++)
            ans[qx[i]]=l;
        return;
    }

    // 终止分支：当前深度区间内的点数 <= B
    if(fc[r]-fc[l-1]<=B){
        int m=0;

        // 关键点编号
        for(int i=l;i<=r;i++)
            for(int u=dhead[i];u;u=dnxt[u])
                rid[u]=m++;

        // idx[x]：x 到根路径上最深的关键点
        for(int t=1;t<=n;t++){
            int u=ord[t],p=fa[u];
            idx[u]=(l<=dep[u] && dep[u]<=r)?u:idx[p];
        }

        // g[u][k]：idx 为 u，且编号属于前 k 个块的点数
        int W=(n+B-1)/B;
        stride=W+1;

        memset(g,0,m*stride*sizeof(int));

        for(int x=1;x<=n;x++){
            int u=idx[x];
            if(u)
                g[rid[u]*stride+(x-1)/B+1]++;
        }

        for(int i=0;i<m;i++)
            for(int j=1;j<=W;j++)
                g[i*stride+j]+=g[i*stride+j-1];

        // 逐个询问处理
        for(int k=fl;k<=fr;k++){
            int id=qx[k];
            int L=qz[id].first;
            int R=qz[id].second;

            for(int i=l;i<=r;i++)
                for(int u=dhead[i];u;u=dnxt[u])
                    val[u]=0;

            // 完整块为 [a,b)，块编号从 0 开始
            int a=(L+B-2)/B;
            int b=R/B;

            if(a<b){
                // 完整块
                for(int i=l;i<=r;i++)
                    for(int u=dhead[i];u;u=dnxt[u]){
                        int t=rid[u]*stride;
                        val[u]=g[t+b]-g[t+a];
                    }

                // 左侧散块
                for(int x=L;x<=a*B;x++){
                    int u=idx[x];
                    if(u)
                        val[u]++;
                }

                // 右侧散块
                for(int x=b*B+1;x<=R;x++){
                    int u=idx[x];
                    if(u)
                        val[u]++;
                }
            }
            else{
                // 没有完整块
                for(int x=L;x<=R;x++){
                    int u=idx[x];
                    if(u)
                        val[u]++;
                }
            }

            // 从深到浅汇总子树贡献
            bool found=false;

            for(int i=r;i>=l && !found;i--){
                for(int u=dhead[i];u;u=dnxt[u]){
                    if(val[u]>=w){
                        ans[id]=i;
                        found=true;
                        break;
                    }

                    if(i>l)
                        val[fa[u]]+=val[u];
                }
            }
        }
        return;
    }

    // 带权二分深度
    int mi=l+1;

    for(int i=1<<__lg(r-l);i;i>>=1)
        if(mi+i<=r &&
           (fc[mi+i-1]-fc[l-1])*2<=fc[r]-fc[l-1])
            mi+=i;

    if(mi<r &&
       (fc[mi]-fc[l-1])*2-fc[r]+fc[l-1]
       <=fc[r]-fc[l-1]-(fc[mi-1]-fc[l-1])*2)
        mi++;

    // co[dfn[x]]：x 所属的 mi 层节点
    memset(co,0,sizeof(co));

    for(int u=dhead[mi];u;u=dnxt[u])
        for(int j=dfn[u][0];j<=dfn[u][1];j++)
            co[j]=u;

    // 扫描线状态初始化
    for(int u=dhead[mi];u;u=dnxt[u])
        occHead[u]=occTail[u]=occCnt[u]=0;

    int idw=0,i1=1;
    int fqx1n=0,fqx2n=0;

    for(int i=fl;i<=fr;i++){
        int id=qx[i];

        while(i1<=qz[id].second && i1<=n){
            int u=co[dfn[i1][0]];

            if(u){
                if(!occCnt[u])
                    occHead[u]=i1;
                else
                    nxtSame[occTail[u]]=i1;

                occTail[u]=i1;
                nxtSame[i1]=0;
                occCnt[u]++;

                if(occCnt[u]>w)
                    occHead[u]=nxtSame[occHead[u]];

                if(occCnt[u]>=w)
                    idw=max(idw,occHead[u]);
            }
            i1++;
        }

        if(qz[id].first<=idw)
            qx2[++fqx2n]=id;
        else
            qx1[++fqx1n]=id;
    }

    memcpy(qx+fl,qx1+1,fqx1n*sizeof(int));
    memcpy(qx+fl+fqx1n,qx2+1,fqx2n*sizeof(int));

    int mid=fl+fqx1n;

    solve(l,mi-1,fl,mid-1);
    solve(mi,r,mid,fr);
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);

    cin>>n>>q>>w;

    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        add(u,v);
        add(v,u);
    }

    dfs();

    for(int i=1;i<=n;i++)
        fc[i]+=fc[i-1];

    for(int i=1;i<=q;i++){
        cin>>qz[i].first>>qz[i].second;
        qx[i]=i;
    }

    if(!q)
        return 0;

    B=max(1,(int)(n/sqrt((double)q)));

    sort(qx+1,qx+q+1,cmp);

    solve(1,mxdep,1,q);

    for(int i=1;i<=q;i++)
        cout<<ans[i]<<'\n';

    return 0;
}
```
