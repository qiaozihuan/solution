并不是很能够理解，题解区的大部分做法都是线段树之类的数据结构。                  

---

实际上这道题，是一道二分搜索练习题。                  
首先思考数字根的实质。我们设 $x$ 的数字根为 $dg(x)$。观察可得一个性质是 $dg(x+y)=dg(dg(x)
+dg(y))$。               
于是猜测数字根的加法，是一种满足结合律和交换律点运算。            

打表可以发现这个东西实际上是 $x$ 对 $9$ 取模的结果。  

::::info[推式子]

$
\begin{aligned}
a_0+10a_1+10^2a_2+\cdots+10^n a_n
&= \sum_{i=0}^{n} a_i 10^i \\
&= \sum_{i=0}^{n} a_i (9+1)^i \\
&\equiv \sum_{i=0}^{n} a_i \cdot 1^i \\
&\equiv \sum_{i=0}^{n} a_i \pmod{9}.
\end{aligned}
$

特别地，除 $0$ 以外，一切余 $0$ 的数在结果中视为 $9$。
::::

      
然后做一个对$9$取余的前缀和，枚举 $0\sim9$，用一个桶记录前缀和。                
查询的时候枚举二分即可。             
$0$ 的情况单独特判区间内有没有即可。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=2e5+5,mod=1e9+7,inf=1e9;
int pre[N],zr[N];
int n,a[N],q;
vector<int>t[9];
bool b[10];
void solve(){
    cin>>n;
    for(int i=0;i<9;i++)t[i].clear();
    pre[0]=zr[0]=0;
    t[0].p_b(0);
    for(int i=1;i<=n;i++){
        cin>>a[i],pre[i]=(pre[i-1]+a[i])%9;
        zr[i]=zr[i-1]+!a[i];
        t[pre[i]].p_b(i);
    }
    cin>>q;
    while(q--){
        int l,r;cin>>l>>r;
        for(int i=0;i<=9;i++)b[i]=0;
        b[0]=(zr[r]-zr[l-1])>0;
        int L=l-1,R=r;
        for(int v1=0;v1<9;v1++){
            auto it1=lower_bound(t[v1].begin(),t[v1].end(),L);
            if(it1==t[v1].end()||*it1>R)continue;
            int x=*it1;
            for(int v2=0;v2<9;v2++){
                auto it2=lower_bound(t[v2].begin(),t[v2].end(),x+1);
                if(it2!=t[v2].end()&&*it2<=R){
                    int d=(v2-v1+9)%9;
                    if(d)b[d]=1;
                }
            }
            auto it3=upper_bound(t[v1].begin(),t[v1].end(),R);
            if(it3!=t[v1].begin()){
                --it3;
                int y=*it3;
                if(x<y&&y-x>zr[y]-zr[x])b[9]=1;
            }
        }
        int c=1;
        for(int i=9;c<=5;i--){
            if(i>=0&&b[i])cout<<i<<' ',c++;
            if(i<0)cout<<"-1 ",c++;
        }
        cout<<'\n';
    }
}
signed main(){
    ios;int T;cin>>T;
    while(T--)solve();
}
```
实际上本题不需要发现数字根的实质，你只需要推出 $dg(x+y)=dg(dg(x)
+dg(y))$ 即可使用前缀和解决。
