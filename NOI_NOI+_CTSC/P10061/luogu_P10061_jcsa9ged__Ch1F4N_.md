考虑维护一个十字链表，并维护权值之差。

不难发现修改和查询都只要暴力修改 $O(n)$ 条边。

考虑怎么找点，我们发现可以在整个网格最外层再维护一些不会变动的点并维护哪些边处于同一直线上。那么就可以从最外层出发一直往里面走找到点了，单次可以 $O(n)$ 找出一行点或者一列点。

旋转改边权考虑在找点的过程中顺便把点的真实权值求出来。

加法改边权的时候直接暴力即可。


然后最后通过记录的差推出所有值就行了。

总共复杂度 $O(nq)$，~~代码还在写~~。

代码写完了，代码本身不难写，难点在卡常。

给出几个卡常技巧：

1. 少用二维数组。

2. 链表在多次修改后访问就会变得不连续，考虑每若干次操作就重构一次。

下面给出参考代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 3114;
const long long mod = 1e9+7;
int ev[maxn*maxn][4];
long long ew[maxn*maxn][4];
long long v[maxn][maxn];
int X1,Y1,X2,Y2,opt;
int n,q;
int dx[4]={0,0,-1,1};
int dy[4]={1,-1,0,0};
long long w[maxn*maxn];
signed matchL[maxn*maxn],matchR[maxn*maxn],matchU[maxn*maxn],matchD[maxn*maxn];
signed stk[maxn*maxn],tp;
int Ln[maxn],Rn[maxn],Dn[maxn],Un[maxn];
int Lw[maxn],Rw[maxn],Dw[maxn],Uw[maxn];
int stkL,stkR,stkD,stkU;
void build(){
    for(int i=1;i<=n;i++){
        int lstu=i*(n+2)+1;
        int u=ev[lstu][0];
        long long resu=0;
        for(int j=1;j<=n;j++){
            int nxtu=0;
            for(int t=0;t<4;t++){
                if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t];
            }
            lstu=u;
            u=nxtu;
            //lstu 是 i 行 j 列
            v[i][j]=resu;
        }
    }
    int tot=0;
    for(int i=0;i<=n+1;i++){
        for(int j=0;j<=n+1;j++){
            tot++;
            for(int t=0;t<4;t++){
                if(i+dx[t]>=0&&i+dx[t]<=n+1&&j+dy[t]>=0&&j+dy[t]<=n+1){
                    ev[tot][t]=(i+dx[t])*(n+2)+j+dy[t]+1;
                    ew[tot][t]=v[i+dx[t]][j+dy[t]]-v[i][j];
                }
            }
        }
    }
}
const int warma = 500;
int main(){
    //freopen("1.in","r",stdin);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        long long res=i+1;
        for(int j=1;j<=n;j++){
            v[i][j]=res;
            res=res*(i+1)%998244353;
        }
    }
    for(int i=0;i<=n+1;i++){
        for(int j=0;j<=n+1;j++){
            for(int t=0;t<4;t++){
                if(i+dx[t]>=0&&i+dx[t]<=n+1&&j+dy[t]>=0&&j+dy[t]<=n+1){
                    ev[i*(n+2)+j+1][t]=(i+dx[t])*(n+2)+j+dy[t]+1;
                    ew[i*(n+2)+j+1][t]=v[i+dx[t]][j+dy[t]]-v[i][j];
                }
            }
        }
    }
    for(int i=1;i<=q;i++){
        if(i%warma==0&&i!=q) build();
        cin>>opt;
        cin>>X1>>Y1>>X2>>Y2;
        if(opt==1){
            if(X1==X2) continue;
            stkL=stkR=stkD=stkU=0;
            //纵向
            int lstu=Y1+1,lstv=Y1;
            int u=ev[lstu][3],v=ev[lstv][3];
            long long resu=0,resv=0;
            for(int i=1;i<=X2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t],w[u]=resu;
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1],resv-=ew[v][t],w[v]=resv;
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=X1){
                    Ln[stkL]=lstu;
                    Lw[stkL++]=lstv;
                }
            }
            lstu=Y2+1,lstv=Y2+2;
            u=ev[lstu][3],v=ev[lstv][3];
            resu=0,resv=0;
            for(int i=1;i<=X2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t],w[u]=resu;
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1],resv-=ew[v][t],w[v]=resv;
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=X1){
                    Rn[stkR]=lstu;
                    Rw[stkR++]=lstv;
                }
            }
            //横向
            lstu=X1*(n+2)+1,lstv=(X1-1)*(n+2)+1;
            u=ev[lstu][0],v=ev[lstv][0];
            resu=resv=0;
            for(int i=1;i<=Y2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t],w[u]=resu;
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1],resv-=ew[v][t],w[v]=resv;
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 列
                if(i>=Y1){
                    Un[stkU]=lstu;
                    Uw[stkU++]=lstv;
                }
            }
            lstu=X2*(n+2)+1,lstv=(X2+1)*(n+2)+1;
            u=ev[lstu][0],v=ev[lstv][0];
            resu=resv=0;
            for(int i=1;i<=Y2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t],w[u]=resu;
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1],resv-=ew[v][t],w[v]=resv;
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 列
                if(i>=Y1){
                    Dn[stkD]=lstu;
                    Dw[stkD++]=lstv;
                }
            }
            for(int i=0;i<stkL;i++){
                matchL[Lw[i]]=Ln[i];
                matchL[Ln[i]]=Lw[i];
            }
            for(int i=0;i<stkR;i++){
                matchR[Rw[i]]=Rn[i];
                matchR[Rn[i]]=Rw[i];
            }
            for(int i=0;i<stkU;i++){
                matchU[Uw[i]]=Un[i];
                matchU[Un[i]]=Uw[i];
            }
            for(int i=0;i<stkD;i++){
                matchD[Dw[i]]=Dn[i];
                matchD[Dn[i]]=Dw[i];
            }
            for(int i=0;i<stkL;i++){
                //Lw[i] Un[stkU-1-i]
                int x=Lw[i],y=Un[stkU-1-i];
                int X=matchL[x],Y=matchU[y];
                for(int t=0;t<4;t++){
                    if(ev[x][t]==X){
                        ev[x][t]=y;
                        ew[x][t]=w[y]-w[x];
                    }
                    if(ev[y][t]==Y){
                        ev[y][t]=x;
                        ew[y][t]=w[x]-w[y];
                    }
                }
            }
            for(int i=0;i<stkD;i++){
                //Dw[i] Ln[i]
                int x=Dw[i],y=Ln[i];
                int X=matchD[x],Y=matchL[y];
                for(int t=0;t<4;t++){
                    if(ev[x][t]==X){
                        ev[x][t]=y;
                        ew[x][t]=w[y]-w[x];
                    }
                    if(ev[y][t]==Y){
                        ev[y][t]=x;
                        ew[y][t]=w[x]-w[y];
                    }
                }
            }
            for(int i=0;i<stkR;i++){
                //Rw[i] Dn[stkD-1-i]
                int x=Rw[i],y=Dn[stkD-1-i];
                int X=matchR[x],Y=matchD[y];
                for(int t=0;t<4;t++){
                    if(ev[x][t]==X){
                        ev[x][t]=y;
                        ew[x][t]=w[y]-w[x];
                    }
                    if(ev[y][t]==Y){
                        ev[y][t]=x;
                        ew[y][t]=w[x]-w[y];
                    }
                }
            }
            for(int i=0;i<stkU;i++){
                //Uw[i] Rn[i]
                int x=Uw[i],y=Rn[i];
                int X=matchU[x],Y=matchR[y];
                for(int t=0;t<4;t++){
                    if(ev[x][t]==X){
                        ev[x][t]=y;
                        ew[x][t]=w[y]-w[x];
                    }
                    if(ev[y][t]==Y){
                        ev[y][t]=x;
                        ew[y][t]=w[x]-w[y];
                    }
                }
            }
        }else{
            int d;
            cin>>d;
            //纵向
            int lstu=Y1+1,lstv=Y1;
            int u=ev[lstu][3],v=ev[lstv][3];
            for(int i=1;i<=X2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1];
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1];
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=X1){
                    int x=lstv,y=lstu;
                    for(int t=0;t<4;t++){
                        if(ev[x][t]==y){
                            ew[x][t]+=d;
                        }
                        if(ev[y][t]==x){
                            ew[y][t]-=d;
                        }
                    }
                }
            }
            lstu=Y2+1,lstv=Y2+2;
            u=ev[lstu][3],v=ev[lstv][3];
            for(int i=1;i<=X2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1];
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1];
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=X1){
                    int x=lstv,y=lstu;
                    for(int t=0;t<4;t++){
                        if(ev[x][t]==y){
                            ew[x][t]+=d;
                        }
                        if(ev[y][t]==x){
                            ew[y][t]-=d;
                        }
                    }
                }
            }
            //横向
            lstu=X1*(n+2)+1,lstv=(X1-1)*(n+2)+1;
            u=ev[lstu][0],v=ev[lstv][0];
            for(int i=1;i<=Y2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1];
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1];
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=Y1){
                    int x=lstv,y=lstu;
                    for(int t=0;t<4;t++){
                        if(ev[x][t]==y){
                            ew[x][t]+=d;
                        }
                        if(ev[y][t]==x){
                            ew[y][t]-=d;
                        }
                    }
                }
            }
            lstu=X2*(n+2)+1,lstv=(X2+1)*(n+2)+1;
            u=ev[lstu][0],v=ev[lstv][0];
            for(int i=1;i<=Y2;i++){
                int nxtu=0,nxtv=0;
                for(int t=0;t<4;t++){
                    if(ev[u][t]==lstu) nxtu=ev[u][t^1];
                    if(ev[v][t]==lstv) nxtv=ev[v][t^1];
                }
                lstu=u,lstv=v;
                u=nxtu,v=nxtv;
                //lstu lstv 第 i 行
                if(i>=Y1){
                    int x=lstv,y=lstu;
                    for(int t=0;t<4;t++){
                        if(ev[x][t]==y){
                            ew[x][t]+=d;
                        }
                        if(ev[y][t]==x){
                            ew[y][t]-=d;
                        }
                    }
                }
            }
        }
    }
    long long base=12345;
    long long ans=0;
    for(int i=1;i<=n;i++){
        int lstu=i*(n+2)+1;
        int u=ev[lstu][0];
        long long resu=0;
        for(int j=1;j<=n;j++){
            int nxtu=0;
            for(int t=0;t<4;t++){
                if(ev[u][t]==lstu) nxtu=ev[u][t^1],resu-=ew[u][t];
            }
            lstu=u;
            u=nxtu;
            //lstu 是 i 行 j 列
            ans=(ans+resu%mod*base)%mod;
            base=base*12345%mod;
        }
    }
    cout<<ans<<"\n";
    return 0;
}
/*
4 1
1 1 2 3 4
*/
```

由于 luogu 太慢了，上述代码只保证在 C++98 下有概率能通过。
