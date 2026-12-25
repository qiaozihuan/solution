注意到这道题考察选手们对于高中物理知识的掌握情况。

首先，我们明确一个显然的性质。对于一根接线柱 $x$，令集合 $A$ 表示将电流流向接线柱 $x$ 的接线柱集合；集合 $B$ 表示接线柱 $x$ 将电流流向的接线柱集合。具体点，有：

$$A \xrightarrow {I_A} x \xrightarrow {I_B} B$$

很显然 $I_A=I_B$，具体点有：

$$\sum_{i\in A}\frac{U_i}{R_i}= \sum_{j\in B}\frac{U_j}{R_j}$$

注意到电压是不方便求解的，我们考虑转换成电势，有：

$$\begin{aligned}\sum_{i\in A}\frac{\varphi(i)-\varphi(x)}{R_i}&=\sum_{j\in B}\frac{\varphi(x)-\varphi(j)}{R_j}\\

\sum_{i \in A}\frac{\varphi(i)-\varphi(x)}{R_i} -\sum_{j\in B}\frac{\varphi(x)-\varphi(j)}{R_j} &= 0\\

\sum_{i \in A}\frac{\varphi(i)-\varphi(x)}{R_i} + \sum_{j\in B}\frac{\varphi(j)-\varphi(x)}{R_j} &=0\\ 

\sum_{i\in A\cup B} \frac{\varphi(i)-\varphi(x)}{R_i} &=0\\

\sum_{i\in A \cup B} \frac{\varphi(i)}{R_i} - \varphi(x)\sum_{i\in A \cup B}\frac {1}{R_i} &=0
\end{aligned}$$

此处简单解释一下为什么可以合并为 $A\cup B$，简单来说就是 $A$ 和 $B$ 是两个完全不相干也不相交的集合，所以说可以直接合并，不用考虑有重复的问题。

因此我们就可以对着 $\varphi (i)$ 求解，枚举每一个 $x$，然后向上述的式子一样构造方程。

然后考虑电阻的问题，注意到这里并没有保证两根接线柱之间只有一根电阻，根据并联法则，有：

$$\frac{1}{R_{\text{总}}}=\frac {1}{R_1} +\frac 1 {R_2} +\cdots + \frac 1 {R_i}$$

因此求电阻的时候应该选择累加而不是直接赋值。

建好方程之后，直接跑高斯消元即可。最后的答案就是二者之间的电势差。

注意一下精度误差。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=210;
const double eps=1e-18;
double U[MAXN],a[MAXN][MAXN],ans[MAXN];
struct Node{int u;double R;};
vector<Node> mp[MAXN];
namespace Tool{
    inline int gauss(int n){
        int row=1;
        for (int col=1;col<=n;col++){
            int pos=row;
            for (int i=row+1;i<=n;i++)if (fabs(a[i][col])>fabs(a[pos][col]))pos=i;
            if (fabs(a[pos][col])<eps)continue;
            if (pos!=row)for (int j=col;j<=n+1;j++)swap(a[pos][j],a[row][j]);
            for (int i=row+1;i<=n;i++){
                if (fabs(a[i][col])<eps)continue;
                double t=a[i][col]/a[row][col];
                for (int j=col;j<=n+1;j++)a[i][j]-=t*a[row][j];
            }
            row++;
        }
        for (int i=row;i<=n;i++){
            bool all_zero=1;
            for (int j=1;j<=n;j++){if (fabs(a[i][j])>eps){all_zero=0;break;}}
            if (all_zero&&fabs(a[i][n+1])>eps)return -1;
        }
        if (row<=n)return 0;
        for (int i=n;i>=1;i--){
            ans[i]=a[i][n+1];
            for (int j=i+1;j<=n;j++)ans[i]-=a[i][j]*ans[j];
            ans[i]/=a[i][i];
        }
        return 1;
    }
}
namespace yixing{
    inline void Main(){
        int n,m,k,q;
        cin>>n>>m>>k>>q;
        for (int i=1;i<=k;i++){int x;cin>>x>>U[x];}
        for (int i=1;i<=m;i++){
            int u,v;double r;cin>>u>>v>>r;
            mp[u].push_back({v,r}),mp[v].push_back({u,r});
        }
        a[0][0]=1;
        for (int i=1;i<=n;i++){
            if (fabs(U[i])>eps){//电压已知
                a[i][i]=1,a[i][n+1]=U[i];
                continue;
            }
            double sum=0;
            for (Node t:mp[i]){
                int j=t.u;
                a[i][j]+=1.0/t.R;
                sum+=1.0/t.R;
            }
            a[i][i]=-sum;
        }
        Tool::gauss(n);
        for (int i=1;i<=q;i++){
            int a,b;cin>>a>>b;
            cout<<fixed<<setprecision(2)<<ans[a]-ans[b]<<"\n";
        }
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}

```
