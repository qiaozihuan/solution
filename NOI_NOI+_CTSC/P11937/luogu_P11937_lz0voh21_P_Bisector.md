设在白格上时到达终点的期望步数为 $E$。设白格个数为 $N$。设第 $i$ 个白格到达终点的期望步数为 $A_i$，则显然有：

$$E=\frac{\sum_{i=1}^NA_i}{N}$$

我们考虑当我们被扔到一个随机白格以后，我们有两种走法：

- 移动到距离当前点最近的白格（包括当前格）“重开”。设该距离为 $t_i$。其中：

  - 如果有相邻的白格，移动至该格，一步，$t_i=1$。
  - 如果没有相邻的白格，绕一圈回到自己，两步，$t_i=2$。

- 直接在不经过任何白点的情况下移动到终点。设该距离为 $T_i$。

易得 $A_i=\min\{E+t_i,T_i\}=\min\{E,T_i-t_i\}+t_i$。

代入上文的式子中有：

$$E=\frac{\sum_{i=1}^N\min\{E,T_i-t_i\}+\sum_{i=1}^N t_i}{N}$$

将格子按照 $T_i-t_i$ 升序排序，枚举第一个大于 $E$ 的 $T_i-t_i$，设该位置为 $j$，有：

$$E=\frac{\sum_{i=1}^j(T_i-t_i)+(N-j+1)E+\sum_{i=1}^N t_i}{N}$$

变形得：

$$E=\frac{\sum_{i=1}^j(T_i-t_i)+\sum_{i=1}^N t_i}{j-1}$$

上式中所有求和均可使用前缀和进行维护。记录 $E$ 的最小值即可。易证当算出的 $E$ 不满足枚举时的条件时一定不优。

除此以外，还有一些 corner cases 需要注意：

- 未必一定要经过白点。有可能直接走是最优的。
- 如果钦定经过白点，要计算距离黑点最近的白点的位置。
- 不要忘了约分。

::::info[代码如下]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define PLL pair<int,int>
#define U6 unsigned long long
#define f first
#define s second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=1;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
#define int long long
const int inf=1e10,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
void init(){}
int a[N2][N2],f[N2][N2],n,m,dx[4]{0,1,-1,0},dy[4]{1,0,0,-1};
void bfs(int x,int y){
    queue<PLL>q;
    q.push({x,y});
    while(!q.empty()){
        PLL h=q.front();
        q.pop();
        int x=h.f,y=h.s;
        for(int i=0;i<4;i++){
            int X=x+dx[i],Y=y+dy[i];
            if(f[X][Y]>inf/100&&a[X][Y])q.push({X,Y}),f[X][Y]=f[x][y]+1;
        }
    }
}
vector<PLL>v;//T-t,t;
B7 GCD(B7 x,B7 y){
    if(x==0||y==0)return x^y;
    if(x<y)swap(x,y);
    return GCD(min(x,y),max(x,y)%min(x,y));
}
struct fraction{
    B7 p,q;
    fraction(B7 x,B7 y){B7 g=GCD(x,y);p=x/g,q=y/g;}
};
bool operator<(fraction a,fraction b){
    return B7(a.p)*b.q<B7(a.q)*b.p;
}
B7 S[N],*s=S+1;
void solve(){
    v.clear();
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            char c;
            cin>>c;
            if(c=='C')a[i][j]=1;
            else a[i][j]=0;
            f[i][j]=inf;
        }
    }
    f[n][m]=0;
    for(int i=0;i<=max(n,m);i++)a[0][i]=a[n+1][i]=a[i][0]=a[i][m+1]=0;
    for(int i=0;i<=max(n,m);i++)f[0][i]=f[n+1][i]=f[i][0]=f[i][m+1]=inf;
    bfs(n,m);
    for(int i=0;i<=max(n,m);i++)a[0][i]=a[n+1][i]=a[i][0]=a[i][m+1]=1;
    int sumt=0;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++){
        if(a[i][j]==0){
            int t=2,T=inf;
            for(int k=0;k<4;k++){
                int I=i+dx[k],J=j+dy[k];
                if(a[I][J]==0)t=1;
                else T=min(T,f[I][J]+1);
            }
            v.pb({T-t,t});
            sumt+=t;
        }
    }
    sort(v.begin(),v.end());
    for(int i=0;i<v.size();i++)s[i]=s[i-1]+v[i].f,s[i]=min(s[i],(B7)inf);
    fraction ans(inf,1);
    for(int i=0;i<v.size();i++){
        ans=min(ans,fraction(s[i]+sumt,i+1));
    }
    for(int i=0;i<=max(n,m);i++)a[0][i]=a[n+1][i]=a[i][0]=a[i][m+1]=0;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)f[i][j]=inf;
    f[1][1]=0,bfs(1,1);
    int ans2=inf;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++){
        if(a[i][j]==0){
            for(int k=0;k<4;k++){
                int I=i+dx[k],J=j+dy[k];
                ans2=min(ans2,f[I][J]+1);
            }
        }
    }
    ans.p+=ans2*ans.q;
    B7 g=GCD(ans.p,ans.q);ans.p/=g,ans.q/=g;
    ans=min(ans,fraction(f[n][m],1));
    cout<<(int)ans.p<<"/"<<(int)ans.q<<endl;
}
```
::::
