题意：给你 $n$ 个点，构造一个简单连通图，使得：每个点的邻居编号异或和相等。

直觉告诉我可以把这 $n$ 个点分成若干组，只要满足各组内的异或和相等就一定有解。发现是对的，因为我们将每个点向所有与它不同组的点连边，那么每个点的权值都是：$(\bigoplus\limits_{i=1}^n i)\oplus k$，$k$ 是每组的权值。

看到上式的 $f(i)=\bigoplus\limits_{i=1}^n i$，我们观察它的性质，发现：

$f(i)=\begin{cases}1,n\bmod 4=1\\n+1,n\bmod 4=2\\0,n \bmod 4=3\\n,n\bmod 4=0\end{cases}$

归纳法易证。那我们对着这个条件分类讨论。

先看 $f(i)=0$ 的情况，随便分，分成两组即可，因为 $a\oplus a=0$。

再看 $f(i)=1$，如果 $i=1$，输出 $0$ 即可，否则我们可以构造三组，每组都是 $1$，比如：$1=2\oplus3=\bigoplus\limits_{i=4}^n i=1$。

接下来是 $f(i)=n+1$，即构造三组，每组为 $n+1$，如果 $n=2$，发现无解，特判一下，否则可以构造出：$1\oplus n=2\oplus(n-1)=\bigoplus\limits_{i=1}^n=n+1$。

最后是 $f(i)=n$，构造三组，每组异或和为 $n$，我们知道 $(n-\operatorname{lowbit}(n))\oplus\operatorname{lowbit}(n)=n$，但如果 $\operatorname{lowbit}(n)=n$ 呢？发现此时无解，因为 $n$ 的出边的权值必定大于等于 $n$，而 $n$ 的权值必定小于 $n$，所以此时无解。否则我们分成 $n=(n-\operatorname{lowbit}(n))\oplus\operatorname{lowbit}(n)=\operatorname{other}$ 即可。
```
#include<bits/stdc++.h>
#define P push_back
using namespace std;
int T,n;
vector<int> p[3];
void print(){
    int a=p[0].size(),b=p[1].size(),c=p[2].size();
    cout<<a*b+a*c+b*c<<'\n';
    for(int v:p[0])for(int u:p[1]) cout<<v<<' '<<u<<'\n';
    for(int v:p[0])for(int u:p[2]) cout<<v<<' '<<u<<'\n';
    for(int v:p[1])for(int u:p[2]) cout<<v<<' '<<u<<'\n';
}
void solve(){
    for(int i=0;i<3;i++) p[i].clear();
    if(n==1){cout<<"0\n";return;}
    if(1<<__lg(n)==n){cout<<"-1\n";return;}
    if(n%4==3){cout<<n-1<<'\n';for(int i=1;i<n;i++) cout<<i<<' '<<n<<'\n';return;}
    if(n%4==0){p[0].P(n);p[1].P(n-(n&-n)),p[1].P(n&-n);for(int i=1;i<n;i++) if(i!=(n&-n)&&i!=n-(n&-n)) p[2].P(i);}
    if(n%4==2){p[0].P(1),p[0].P(n),p[1].P(2),p[1].P(n-1);for(int i=3;i<n-1;i++) p[2].P(i);}
    if(n%4==1){p[0].P(1),p[1].P(2),p[1].P(3);for(int i=4;i<=n;i++) p[2].P(i);}
    print();
}
int main(){
    cin>>T;
    while(T--) cin>>n,solve();
    return 0;
}
```
