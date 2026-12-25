本文主要是大致梳理一下算法流程，并提供一个较为简洁的代码实现。

认为有 $n$ 个变量 $x_i$，$m$ 个 $\le b_i$ 的限制，最大化一个 $\sum a_{i}x_i$。

下文中称呼基变量集合为 $B$，非基变量集合为 $N$，非基变量都为 $0$。


1. 得到松弛型，$n+m$ 个变量，形如：
   $$
   ans=\sum_{i\in N}c_ix_i\\
   \forall i\in B,x_i=b_i+\sum_{j\in N}a_{i,j}x_j
   $$

3. 转轴（pivot）：们选取一个非基本变量作为**替入变量**，选取一个基本变量作为**替出变量**，交换两者的类型。

4. 求解过程：若有一个基本解可行（满足了所有约束），每次选取答案中系数为正的变量 $x_i$ 作为替入变量，找到对其限制最严的一个基本变量作为替出变量，进行转轴。

   转不动了就是最优解。

5. 找到一组初始的基本解可行：

   新增一个变量 $x_{n+m+1}$，把每个约束变为 $-x_{n+m+1}+\sum_{j=1}^na_{i,j}x_j\le b_i$，只用最大化 $-x_{n+m+1}=z$。

   当 $z=0$ 的时候，得到一组原线性规划的可行解，那么我们对这个新的线性规划问题 $L$ 求解即可。

   若 $\forall i,b_i\ge 0$，都赋值为 $0$ 即可。

   反之找到最小的那个 $b_i$，对 $x_0,x_i$ 进行转轴，转轴后必然满足 $\forall i,b_i\ge 0$。

   那么再进行上述操作，将其解出。

   需要注意，若 $x_{n+m+1}$ 此时变为了基变量，需要随便找个数把他转轴为非基变量。

   最后还要还原 $c_i$。

   若 $L$ 无解（即解出来的数 $\neq 0$，此时即 $z=x_{n+m+1}\neq \sum_{i\in N} c_ix_i$），即原问题无解。


```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
#define ALL(x) (x).begin(),(x).end()
#define db long double
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=205;
const db eps=1e-8,INF=1e9;
db a[N][N],C[N],A[N][N];
int n,m,id[N],tp[N],op;
db Abs(db x){return x<eps?-x:x;}
void pivot(int r,int c,int op){
    swap(id[r+n+op],id[c]);
    db tmp=-a[r][c];a[r][c]=-1;
    if(a[r][c]>eps){tmp*=-1;for(int i=0;i<=n+op;i++)a[r][i]*=-1;}
    for(int i=0;i<=n+op;i++) a[r][i]/=tmp;
    for(int i=0;i<=m;i++)if(i!=r&&Abs(a[i][c])>=eps){
        tmp=a[i][c];a[i][c]=0;
        for(int j=0;j<=n+op;j++) a[i][j]+=tmp*a[r][j];
    }
}
void solve(){
    for(int i=1;i<=n+m+1;i++) id[i]=i;//初始矩阵中 x_i，现在为 x_id_i
    db w=-eps,tmp;int i=0,j=0;
    for(int k=1;k<=m;k++) if(a[k][0]<w) w=a[k][0],i=k;
    if(i){
    	for(int k=1;k<=n;k++) C[k]=a[0][k],a[0][k]=0;
    	for(int k=1;k<=m;k++) a[k][n+1]=1;
        a[0][n+1]=-1;
        pivot(i,n+1,1);
        while(1){
     	   i=0,j=0;w=eps,tmp;
        	for(int k=1;k<=n+1;k++) if(a[0][k]>w) w=a[0][(j=k)];
        	if(!j) break;w=INF;
            for(int k=1;k<=m;k++) if(a[k][j]<-eps&&(!i||-a[k][0]/a[k][j]<w))w=-a[k][0]/a[k][j],i=k;
        	if(!i) return puts("Infeasible"),void(0);
        	pivot(i,j,1);
    	}	
        if(Abs(a[0][0])>eps) return puts("Infeasible"),void(0);
    	for(int k=n+2;k<=n+m+1;k++) if(id[k]==n+1){
            for(int j=1;j<=n+1;j++)if(Abs(a[k-n-1][j])>eps){pivot(k-n-1,j,1);break;}
            break;
        }
        for(int k=1;k<=n;k++)if(id[k]==n+1){
            swap(id[k],id[n+1]);
    		for(int l=0;l<=m;l++)swap(a[l][k],a[l][n+1]);
    	}
    	for(int i=n+1;i<=n+m;i++) id[i]=id[i+1];
    	for(int i=1;i<=n+m;i++) id[i]-=(id[i]>n);
        for(int i=0;i<=n;i++)a[0][i]=0;
    	for(int k=0;k<=m;k++)a[k][n+1]=0; 
        for(int i=1;i<=n;i++)if(id[i]<=n) a[0][i]+=C[id[i]];
    	for(int i=1;i<=m;i++) if(id[i+n]<=n){
            for(int j=0;j<=n;j++) a[0][j]+=C[id[i+n]]*a[i][j];
    	}
    }
    while(1){
        i=0,j=0;w=eps,tmp;
        for(int k=1;k<=n;k++) if(a[0][k]>w) w=a[0][(j=k)];
        if(!j) break;w=INF;
        for(int k=1;k<=m;k++) if(a[k][j]<-eps&&(!i||-a[k][0]/a[k][j]<w))w=-a[k][0]/a[k][j],i=k;
        if(!i) return puts("Unbounded"),void(0);
        pivot(i,j,0);
    }
    memset(tp,0,sizeof(tp));
    printf("%.9Lf\n",a[0][0]);
	if(!op)return;
    for(int i=n+1;i<=n+m;i++) if(id[i]<=n) tp[id[i]]=i-n;
    for(int i=1;i<=n;i++){
        if(!tp[i]) printf("0.000000000 ");
        else printf("%.9Lf ",a[tp[i]][0]);
    }
}
int main(){
    n=rd(),m=rd();op=rd();
    for(int i=1;i<=n;i++) scanf("%Lf",&a[0][i]);
    for(int i=1;i<=m;i++){
        for(int j=1;j<=n;j++) scanf("%Lf",&a[i][j]),a[i][j]*=-1;
        scanf("%Lf",&a[i][0]);
    }
    solve();
    return 0;
}
```
