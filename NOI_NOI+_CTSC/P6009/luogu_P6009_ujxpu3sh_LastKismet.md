注意到 $k$ 异常小。设计 $f(i,j)$ 表示考虑到 $i$，上一个数是 $j$ 的选数方案数。转移就是 $f(i,a_i)\gets \sum_{j\le a_i}f(i-1,j)$，其余维度继承。

考虑区间查询呢。你发现倒着做也是容易的，把两段序列进行一个拼接也是容易的（需要额外开一维记录起始值），所以直接挂上猫树即可。

但是空间爆了。把询问离线下来即可。

```cpp
const int N=1e5+5,T=20,K=22,Q=2e5+5;

int n,k,nn;

int a[N];

struct query{int l,r,id;};
mint ans[Q];
vec<query> vq[T][N];
int lg[N];
mint f[N][K],g[K][K];
void build(){
    per(h,lg[nn-1],0){
        repl(i,0,nn)rep(j,0,k+1)f[i][j]=0;
        repl(fk,0,nn/(1<<h+1)){
            int l=fk*(1<<h+1),r=(fk+1)*(1<<h+1)-1;
            int m=l+r>>1;
            rep(t,1,k)rep(j,1,k)g[t][j]=0;g[a[m]][a[m]]=1;
            f[m][0]=1;rep(t,1,k)rep(j,1,k)f[m][t]+=g[t][j];
            per(i,m-1,l){
                rep(t,1,k)rep(j,a[i],k)g[t][a[i]]+=g[t][j];++g[a[i]][a[i]];
                f[i][0]=1;rep(t,1,k)rep(j,1,k)f[i][t]+=g[t][j];
            }
            ++m;
            rep(t,1,k)rep(j,1,k)g[t][j]=0;g[a[m]][a[m]]=1;
            f[m][k+1]=1;rep(t,1,k)rep(j,1,k)f[m][t]+=g[t][j];
            per(j,k,0)f[m][j]+=f[m][j+1];
            rep(i,m+1,r){
                rep(t,1,k)per(j,a[i],1)g[t][a[i]]+=g[t][j];++g[a[i]][a[i]];
                f[i][k+1]=1;rep(t,1,k)rep(j,1,k)f[i][t]+=g[t][j];
                per(j,k,0)f[i][j]+=f[i][j+1];
            }
            for(auto qq:vq[h][fk]){
                auto [lq,rq,id]=qq;
                rep(i,0,k)ans[id]+=f[lq][i]*f[rq][i];
            }
        }
    }
}

void INIT(){}
void MAIN(){
    read(n,k);nn=1;while(nn<n)nn<<=1;
    rep(i,2,nn)lg[i]=lg[i>>1]+1;
    repl(i,0,n)read(a[i]);
    int q;read(q);
    rep(i,1,q){
        int l,r;read(l,r);--l,--r;
        int h=lg[l^r];
        if(l!=r)vq[h][l/(1<<h+1)].pub(query{l,r,i});
        else ans[i]=2;
    }
    build();
    rep(i,1,q)put(ans[i]);
}
```
