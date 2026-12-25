这个题有点好玩啊。

首先看到特殊性质，显然，将若有和第一个点连的边删掉，就是一棵树。

那么只要考虑树上最短路，和与第一个点作为中转点的最小值。

发现边不多，启发我们转化为树形结构，首先来找性质。

发现是网格图，那么有三角形法则，一边小于另两边之和。

由此可知，两个点的最短路和它们之后加入的点没有任何关系。

其次发现点都是在之前的两个点基础上加入的，那么这个新点若是想要到其他原本的点，必须经过这两个点。

于是我们将这两个点放到树上，每次在下面加新点（建边方式其他题解讲的很清楚了），那么我们求两点之间最短路时，就相当于不断将必须经过的两个点，他们之间用最短路转移。

这样就能快速求出最短路了，发现转移类似矩阵转移，那么就可以直接倍增优化了。

注意可能可以在最近公共祖先的儿子统计答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
struct node{
    double x,y;
}Dian[200005];
struct Edge{
    int x,y;
}T_d[200005];
double jvli(int id1,int id2){
    return sqrt((Dian[id1].x-Dian[id2].x)*(Dian[id1].x-Dian[id2].x)+(Dian[id1].y-Dian[id2].y)*(Dian[id1].y-Dian[id2].y));
}
struct Node{
    double a[2][2];
    Node(){
        a[0][0]=a[0][1]=a[1][0]=a[1][1]=1e18;
    }
    void insert(int Id,int x,int y){
        a[0][0]=jvli(T_d[Id].x,x);
        a[1][0]=jvli(T_d[Id].x,y);
        a[0][1]=jvli(T_d[Id].y,x);
        a[1][1]=jvli(T_d[Id].y,y);
    }
    void print(){
        cout<<a[0][0]<<" "<<a[0][1]<<'\n';
        cout<<a[1][0]<<" "<<a[1][1]<<'\n';
    }
}zhi[200005][21],C;
Node chen(Node A,Node B){
    C.a[0][0]=C.a[0][1]=C.a[1][0]=C.a[1][1]=1e18;
    for(int i=0;i<=1;i++){
        for(int j=0;j<=1;j++){
            for(int k=0;k<=1;k++){
                C.a[j][i]=min(C.a[j][i],A.a[k][i]+B.a[j][k]);
            }
        }
    }
    return C;
}
int jp[200005][21],n,cnt=1,dep[200005];
map<pair<int,int> ,int> ma;
int Id[200005][2];
double solve(int Z_Qi1,int Z_Qi2,int X,int Y){
    Node Qi1,Qi2;
    Qi1.a[0][0]=jvli(Z_Qi1,T_d[X].x);
    Qi1.a[1][0]=jvli(Z_Qi1,T_d[X].y);
    Qi2.a[0][0]=jvli(Z_Qi2,T_d[Y].x);
    Qi2.a[1][0]=jvli(Z_Qi2,T_d[Y].y);
    if(X==Y){
        return min(Qi1.a[0][0]+Qi2.a[0][0],Qi1.a[1][0]+Qi2.a[1][0]);
    }
    if(dep[X]<dep[Y]){
        swap(X,Y);
        swap(Qi1,Qi2);
    }
    int Id=20;
    while(Id>=0){
        if(dep[X]-dep[Y]>=(1<<Id)){
            Qi1=chen(Qi1,zhi[X][Id]);
            X=jp[X][Id];
        }
        Id--;
    }
    if(X==Y){
        return min(Qi1.a[0][0]+Qi2.a[0][0],Qi1.a[1][0]+Qi2.a[1][0]);
    }
    Id=20;
    while(Id>=0){
        if(jp[X][Id]!=jp[Y][Id]){
            Qi1=chen(Qi1,zhi[X][Id]);
            Qi2=chen(Qi2,zhi[Y][Id]);
            X=jp[X][Id];
            Y=jp[Y][Id];
        }
        Id--;
    }
    double daan=1e18;
    if(T_d[X].x==T_d[Y].x){
        daan=min(daan,Qi1.a[0][0]+Qi2.a[0][0]);
    }
    if(T_d[X].x==T_d[Y].y){
        daan=min(daan,Qi1.a[0][0]+Qi2.a[1][0]);
    }
    if(T_d[X].y==T_d[Y].x){
        daan=min(daan,Qi1.a[1][0]+Qi2.a[0][0]);
    }
    if(T_d[X].y==T_d[Y].y){
        daan=min(daan,Qi1.a[1][0]+Qi2.a[1][0]);
    }
    Qi1=chen(Qi1,zhi[X][0]);
    Qi2=chen(Qi2,zhi[Y][0]);
    return min(daan,min(Qi1.a[0][0]+Qi2.a[0][0],Qi1.a[1][0]+Qi2.a[1][0]));
}
int main(){
    cin>>Dian[1].x>>Dian[1].y;
    cin>>Dian[2].x>>Dian[2].y;
    dep[1]=1;
    T_d[1].x=1;
    T_d[1].y=2;
    ma[make_pair(1,2)]=1;
    Id[1][0]=Id[1][1]=Id[2][0]=Id[2][1]=1;
    n=2;
    int Q;
    cin>>Q;
    for(int i=1;i<=Q;i++){
        char opt;
        cin>>opt;
        if(opt=='d'){
            int x,y,A,B;
            cin>>A>>B>>x>>y;
            if(x>y){
                swap(x,y);
            }
            Dian[++n].x=A;
            Dian[n].y=B;
            T_d[++cnt].x=x;
            T_d[cnt].y=n;//x与n
            if(T_d[cnt].x>T_d[cnt].y){
                swap(T_d[cnt].x,T_d[cnt].y);
            }
            ma[make_pair(T_d[cnt].x,T_d[cnt].y)]=cnt;
            T_d[++cnt].y=y;
            T_d[cnt].x=n;//y与n
            if(T_d[cnt].x>T_d[cnt].y){
                swap(T_d[cnt].x,T_d[cnt].y);
            }
            ma[make_pair(T_d[cnt].x,T_d[cnt].y)]=cnt;
            Id[n][0]=cnt-1;
            Id[n][1]=cnt;
            zhi[cnt-1][0].insert(cnt-1,x,y);
            zhi[cnt][0].insert(cnt,x,y);
            dep[cnt]=dep[cnt-1]=dep[ma[make_pair(x,y)]]+1;
            jp[cnt][0]=jp[cnt-1][0]=ma[make_pair(x,y)];
            for(int i=1;i<=20;i++){
                jp[cnt][i]=jp[jp[cnt][i-1]][i-1];
                jp[cnt-1][i]=jp[jp[cnt-1][i-1]][i-1];
                zhi[cnt][i]=chen(zhi[cnt][i-1],zhi[jp[cnt][i-1]][i-1]);
                zhi[cnt-1][i]=chen(zhi[cnt-1][i-1],zhi[jp[cnt-1][i-1]][i-1]);
            }
        }else{
            int x,y;
            cin>>x>>y;
            double daan=min(solve(x,y,Id[x][0],Id[y][0]),min(solve(x,y,Id[x][1],Id[y][0]),min(solve(x,y,Id[x][0],Id[y][1]),solve(x,y,Id[x][1],Id[y][1]))));
            printf("%.6lf\n",daan);
        }
    }
    return 0;
}
```
