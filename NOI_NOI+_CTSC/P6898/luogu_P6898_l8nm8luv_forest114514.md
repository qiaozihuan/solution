虽然这应该是一个 $O(n^2\log n+\frac{n^3}{w})$ 的做法，但是因为常数太大了在本题和 $n=2000$ 的随机数据下都被 $O(n^3+\frac{n^3 \log n}{w})$ 打爆了。

枚举 $D(A)\leq x$，显然 $D(A)$ 越小 $D(B)$ 越大，所以只用 check $O(n^2)$ 次 $D(A)\leq x,D(B)\leq y$ 的合法性。

我们相当于知道 $i\in A$ 或者 $i\in B$ 的时候，另外一个 $j$ 是否能再同一个集合内，这样直接 2-SAT 是 $O(n^2)$ 的，于是我们可以做到 $O(n^4)$，但显然过不去。

剩下的优化需要暂时脱离 2-SAT 思考，感觉优化形式上和校园旅行差不多，不过本题不是这么明显。

不妨认为 $D(A)\geq D(B)$，我们枚举 $D(A)=X$，显然对于 $dis(i,j)>X$ 就不能有连边，我们把 $dis(i,j)>X$ 的点对两两连一条边，显然我们需要划分成两个集合使得两个集合内两两没有连边，显然这是一个二分图，我们每一次新增一些边判断是否二分图可以带权并查集维护，容易做到 $O(n^2)$。

然后此时显然我们对于这个二分图只用按时间保留一个生成森林中的边，就能传递能否再一个集合的信息了，显然只用保留最小生成森林中的边。

注意到我们此时就只用考虑 $O(n)$ 个有效的 $D(A)$，然后再考虑 $D(B)$ 就可以二分答案只用做 $O(n\log n)$ 次 2-SAT，可以做到 $O(n^3\log n)$，已经可以通过本题了。

对于一个 $D(A)$，我们考虑在二分的时候暴力维护对应的图，注意到只用修改 $O(n^2)$ 次图，然后跑 $O(\log n)$ 次 2-SAT，使用 bitset 优化 Kosaraju 的话可以做到 $O(n^3+\frac{n^3\log n}{w})$，可以认为是 $O(n^3)$。

还能再优化，显然 $D(A)$ 越大合法的最小的 $D(B)$ 也就越小，考虑整体二分套二分，我们每次可以二分找出的 $D(A)\leq S_{mid}$ 时可以找到的最小的合法的 $D(B)$，然后递归成子问题，此时限制的值域区间也会缩减。

这样我们调用 2-SAT 的次数是 $T(m,n)=T(X,\frac{n}{2})+T(m-X,\frac{n}{2})+O(\log m)$，直觉告诉我们 $X$ 均分才能卡满，于是可以认为调用次数是 $T(n^2,n)=2T(\frac{n^2}{2},\frac{n}{2})+O(\log n^2)=O(n)$ 的，于是 2-SAT 的部分时间复杂度为 $O(\frac{n^3}{w})$。

然后考虑移动值域限制的时候边的修改次数，每一层二分的修改次数是二分长度规模的，而且我们移动值域可以借鉴决策单调性分治也是值域长度的，于是我们还是可以得到 $T(m,n)=T(X,\frac{n}{2})+T(m-X,\frac{n}{2})+O(m+n)$， 这样可以粗略估计 $T(n^2,n)=O(n^2\log n)$，于是我们只用修改 $O(n^2\log n)$ 次边。

最后我们就能做到 $O(n^2\log n+\frac{n^3}{w})$ 了，应该没有假吧，如果假了请指出一下谢谢。

注意特判只有一个集合的情况，显然答案就是最大边权。

code：

```cpp
bool _ST;
const int N=205;
int n,a[N][N],ans;
int fa[N],w[N];
int getf(int x){
	if(x==fa[x]) return x;
	int p=getf(fa[x]);
	w[x]^=w[fa[x]];
	return fa[x]=p;
}

bitset<N*2> e[N*2],g[N*2],vis;
int st[N*2],top,col[N*2],cc;
void dfs1(int x){
    vis[x]=1;
    for(int y=((~vis)&e[x])._Find_first();y<vis.size();y=((~vis)&e[x])._Find_next(y)) dfs1(y);
    st[++top]=x;
}
void dfs2(int x){
    col[x]=cc,vis[x]=1;
    for(int y=((~vis)&g[x])._Find_first();y<vis.size();y=((~vis)&g[x])._Find_next(y)) dfs2(y);
}
int c[N*N],ct;
vector<pii> opt[N*N],buk;
pii s[N*N];
int cl,cr,tot;
bool check(int val,int qmid){
     while(cl&&a[s[cl].fi][s[cl].sc]>val){
        e[s[cl].fi][s[cl].sc+n]=e[s[cl].sc][s[cl].fi+n]=1;
        g[s[cl].sc+n][s[cl].fi]=g[s[cl].fi+n][s[cl].sc]=1;
        --cl;
    }
    while(cl<tot&&a[s[cl+1].fi][s[cl+1].sc]<=val){
        ++cl;
        e[s[cl].fi][s[cl].sc+n]=e[s[cl].sc][s[cl].fi+n]=0;
        g[s[cl].sc+n][s[cl].fi]=g[s[cl].fi+n][s[cl].sc]=0;
    }
    while(cr&&a[s[cr].fi][s[cr].sc]>qmid){
        e[s[cr].fi+n][s[cr].sc]=e[s[cr].sc+n][s[cr].fi]=1;
        g[s[cr].sc][s[cr].fi+n]=g[s[cr].fi][s[cr].sc+n]=1;
        --cr;
    }
    while(cr<tot&&a[s[cr+1].fi][s[cr+1].sc]<=qmid){
        ++cr;
        e[s[cr].fi+n][s[cr].sc]=e[s[cr].sc+n][s[cr].fi]=0;
        g[s[cr].sc][s[cr].fi+n]=g[s[cr].fi][s[cr].sc+n]=0;
    }

   	top=0,vis.reset();
    rep(i,1,n*2) if(!vis[i]) dfs1(i);
    vis.reset();
    per(i,top,1) if(!vis[st[i]]) cc=st[i],dfs2(st[i]);
    
    rep(i,1,n) if(col[i]==col[i+n]) return false;
    return true;
}
void divide(int l,int r,int L,int R){
    if(l>r||L>R) return;
    int mid=l+r>>1,val=a[buk[mid].fi][buk[mid].sc];

    int ql=L,qr=R;
    while(ql<qr){
        int qmid=ql+qr>>1;
        if(check(val,qmid)) qr=qmid;
        else ql=qmid+1;
    }
    if(check(val,ql)) ans=min(ans,c[val]+c[ql]);

    divide(l,mid-1,ql,R);
    divide(mid+1,r,L,ql);
}
bool _ED;
signed main(){
	fprintf(stderr,"%.20lf MB\n",(&_ST-&_ED)/1048576.0);
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
    read(n);
    c[++ct]=0;
    rep(i,1,n) rep(j,i+1,n) read(a[i][j]),c[++ct]=a[i][j];
    sort(c+1,c+1+ct),ct=unique(c+1,c+1+ct)-c-1,ans=c[ct];
    
    rep(i,1,n) rep(j,i+1,n) a[i][j]=a[j][i]=lower_bound(c+1,c+1+ct,a[i][j])-c,opt[a[i][j]].pb({i,j}),s[++tot]={i,j};
    
    sort(s+1,s+1+tot,[&](pii x,pii y){return a[x.fi][x.sc]<a[y.fi][y.sc];});
    rep(i,1,n) fa[i]=i;

    bool fl=1;
    per(i,ct,1){

        for(auto j:opt[i]){
            int u=j.fi,v=j.sc;
            int fu=getf(u),fv=getf(v);
            if(fu==fv){
                if(w[u]==w[v]){buk.pb(j),fl=0;break;}
                continue;
            }
            buk.pb(j);
            w[fu]=w[u]^w[v]^1,fa[fu]=fv;
        }
        if(!fl) break;
    }
    if(fl) buk.pb({0,0});
    cl=cr=tot;
    reverse(buk.begin(),buk.end());
    divide(0,buk.size()-1,1,ct);
    write(ans,'\n');
	fprintf(stderr,"%.4lf s\n",1.0*clock()/CLOCKS_PER_SEC);
	return 0;
}
```
