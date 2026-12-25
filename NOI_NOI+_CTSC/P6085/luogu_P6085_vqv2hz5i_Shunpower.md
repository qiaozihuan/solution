感觉现有题解都在扯淡。- -

-------------

显然这意味着 $1$ 所在的连通块存在欧拉回路。欧拉回路指引我们状压点的度数，据此我们容易获得一个 $\mathcal O(B(n)2^n\text{Poly}(n))$ 的做法，用 $\mathcal O(B(n))$ 来存储连通性。

考虑我们从一条一条加入边的角度来思考是比较困难的，因为我们不可避免地在过程中需要合并连通块。所以不妨转化成从点的角度思考，这样我们把连通块一个点一个点地塞进去，就不存在问题了。

然后问题就变成了怎么知道关键边有没有加入进去，以及怎么计算这部分贡献。我们不妨简单地把关键边的部分放到最后考虑（先全部塞进去又会需要合并连通块），这样贡献和度数的影响仍然很好算，但最后全部加入的时候连通性会比较麻烦。所以我们在加点的时候，应该认为关键边可以贡献到连通性，但它对答案的贡献是 $0$。

所以我们的操作指南就很明确了。我们先把连通块通过每次加点 dp 出来，最后再加入关键边。

考虑这个 dp 怎么写。显然我们同样要维护到奇偶性。但是注意到我们是在加点，所以我们永远只需要维护和 $1$ 相连的点的奇偶性。于是我们只需要 $3$ 进制：是否和 $1$ 连通，和 $1$ 连通的话还需要维护奇偶性。

因为生成连通块的顺序在状态当中的转移无法确定，所以我们要用最短路算法来转移。

然而这样复杂度比较差。因为如果我们要在 dp 连通块的同时考虑内部加边改变奇偶性的话，复杂度将来到跑满的 $\mathcal O(3^n(n^2+(m+k)))$，难以通过。但是你发现这是根本不必要的：我们完全可以先把连通块 dp 出来，保留关键边端点和 $1$ 连通的那些状态，这样连通性就不重要了。我们再用 $\mathcal O(2^n(m+k))$ 的复杂度做一遍加边改变奇偶性即可。

最短路的部分直接用 SPFA 就快得飞起。实现时注意细节，关键边可以用两次也太阴间了。

```cpp
int n,k,m;
struct edge{
    int x,y;
    ll z;
} E[300];
ll f[1594324];
bool vis[1594324];
ll g[2][1<<13];
queue <int> q;
int pow3[15];
ll dis[15][15];
bool key[15][15];
bool bol[15];
// #define Ltp cute
int main(){
#ifdef Ltp
    freopen("hack.txt","r",stdin);
    freopen("out.txt","w",stdout);
#endif
    ios::sync_with_stdio(false);
    memset(dis,0x3f,sizeof dis);
    cin>>n>>k;
    pow3[0]=1;
    fr1(i,1,n) pow3[i]=3*pow3[i-1];
    int sum=0;
    fr1(i,1,k){
        cin>>E[i].x>>E[i].y>>E[i].z;
        bol[E[i].x]=bol[E[i].y]=1;
        key[E[i].x][E[i].y]=key[E[i].y][E[i].x]=1;
    }
    cin>>m;
    fr1(i,k+1,k+m){
        cin>>E[i].x>>E[i].y>>E[i].z;
        dis[E[i].x][E[i].y]=min(E[i].z,dis[E[i].x][E[i].y]);
        dis[E[i].y][E[i].x]=min(E[i].z,dis[E[i].y][E[i].x]);
    }
    memset(f,0x3f,sizeof f);
    f[2]=0;
    q.push(2);
    while(!q.empty()){
        int S=q.front();
        q.pop();
        vis[S]=0;
        fr1(i,0,n-1){
            if(S/pow3[i]%3==0){
                fr1(j,0,n-1){
                    if(S/pow3[j]%3>0){
                        int c=S/pow3[j]%3;
                        int T=S+pow3[i]+(c==1?pow3[j]:-pow3[j]);
                        if(f[T]>f[S]+dis[j+1][i+1]){
                            f[T]=f[S]+dis[j+1][i+1];
                            if(!vis[T]) q.push(T),vis[T]=1;
                        }
                        if(key[j+1][i+1]){
                            T=S+2*pow3[i];
                            if(f[T]>f[S]){
                                f[T]=f[S];
                                if(!vis[T]) q.push(T),vis[T]=1;
                            }
                        }
                    }
                }
            }
        }
    }
    int op=0;
    memset(g,0x3f,sizeof g);
    fr1(S,0,pow3[n]-1){
        bool flg=1;
        fr1(i,0,n-1){
            if(bol[i+1]&&S/pow3[i]%3==0) flg=0;
        }
        if(flg){
            int T=0;
            ll w=f[S];
            fr1(i,0,n-1){
                if(S/pow3[i]%3==1) T|=(1<<i);
            }
            fr1(i,1,k){
                T^=(1<<E[i].x-1);
                T^=(1<<E[i].y-1);
                w+=E[i].z;
            }
            g[0][T]=min(g[0][T],w);
        }
    }
    fr1(i,1,k+m){
        fr1(S,0,(1<<n)-1) g[op^1][S]=min(g[op^1][S],g[op][S]);
        fr1(S,0,(1<<n)-1) g[op^1][S^(1<<E[i].x-1)^(1<<E[i].y-1)]=min(g[op^1][S^(1<<E[i].x-1)^(1<<E[i].y-1)],g[op][S]+E[i].z);
        memset(g[op],0x3f,sizeof g[op]);
        op^=1;
    }
    cout<<g[op][0]<<'\n';
    ET;
}
//ALL FOR Zhang Junhao.
```
