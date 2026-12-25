不理解为什么要用格雷码之类神奇的东西（~~也有可能是我太菜了~~）。

## 思路

注意到 $n \le 18$，容易想到时间复杂度中肯定会有 $2^n$。

考虑这个 $2^n$ 有什么用。注意到，绝对值有一个优美的性质：$|x|=\max(x,-x)$。在本题中，则有

$$
\sum_{i=1}^{n}|r_i-x_i|
=\sum_{i=1}^{n} \max(r_i-x_i,x_i-r_i)
$$

由此，我们可以尝试枚举每一个 $|r_i-x_i|$ 的值是 $r_i-x_i$ 还是 $x_i-r_i$，即枚举 $o_i \in \{1,-1\}$，使得 $|r_i-x_i|=o_i(r_i-x_i)$。那么就有

$$
\begin{aligned}

\sum_{i=1}^{n}|r_i-x_i|
&=\sum_{i=1}^{n} o_i(r_i-x_i) \\
&=\sum_{i=1}^{n} o_i r_i -\sum_{i=1}^{n} o_i x_i

\end{aligned}
$$

由于 $x_i$ 是给定的，所以 $\sum_{i=1}^{n} o_i x_i$ 为一个定值。于是我们的目标就是最大化 $\sum_{i=1}^{n} o_i r_i$。

考虑第 $j$ 道题目。

- 若学生 $i$ 第 $j$ 道题目是正确的，则对 $\sum_{i=1}^{n} o_i r_i$ 的贡献即为 $o_i$。
- 否则，学生 $i$ 第 $j$ 道题目是错误的，贡献为 $0$。

不妨设第 $i$ 位学生的第 $j$ 道题的答案为 $s_{i,j}$，第 $j$ 道题目的标准答案为 $t_j$，则该题的贡献为 $\sum_{i=1}^n [s_{i,j}=t_j]o_i$，那么我们只要贪心地选择每一道题贡献更大的即可。

有时候我们选择的 $o_i(r_i-x_i)$ 可能为负数，但是这并不会影响答案（因为这一定更劣）。

然后就做完了？

注意到，这个算法的时间复杂度为 $O(2^n n m)$，无法通过。

考虑一些返祖的做法。我们不循环枚举状态，而是直接采用 dfs. 注意到，如果一边 dfs 一边累加贡献，时间复杂度好像就变成了 $O(2^n m)$，跑得飞快。

然后真的做完了。

## 代码

代码实现可能与上文讲解的有一点不一样，代码中先钦定了所有答案均为 A，然后计算了 A 变成 B 的贡献。

```cpp line-numbers
#include<bits/stdc++.h>

using namespace std;

#define rp(i,j,k) for(int i=(j);i<=(k);i++)
#define pr(i,j,k) for(int i=(j);i>=(k);i--)
#define pii pair<int,int>
#define mp make_pair
#define eb emplace_back
#define fi first
#define se second
#define vi vector<int>
#define sz(x) ((int)(x).size())
#define ll long long
void gmax(int &x,int y){x=max(x,y);}
void gmin(int &x,int y){x=min(x,y);}

#ifdef DEBUG
#define debug(x) cerr<<#x<<" = "<<(x)<<"\n";
#else
#define debug(x) 0
#endif

const int N=305;

int n,m,p[N];
int w[N],sum,ans;
string s[N],anss;
bool output=false;

void dfs(int t){
    if(t==n+1){
        int res=sum;
        rp(i,1,m)
            res+=max(0,w[i]);
        if(res>ans){
            ans=res;
            anss="";
            rp(i,1,m)
                if(w[i]>=0)anss+="B";
                else anss+="A";
        }
        return;
    }
    sum-=p[t];
    rp(i,1,m)
        if(s[t][i]=='A')sum++,w[i]--;
        else w[i]++;
    dfs(t+1);
    sum+=p[t];
    rp(i,1,m)
        if(s[t][i]=='A')sum--,w[i]++;
        else w[i]--;
    sum+=p[t];
    rp(i,1,m)
        if(s[t][i]=='A')sum--,w[i]++;
        else w[i]--;
    dfs(t+1);
    sum-=p[t];
    rp(i,1,m)
        if(s[t][i]=='A')sum++,w[i]--;
        else w[i]++;
    return;
}

void solve(){
    cin>>n>>m;
    rp(i,1,n)
        cin>>p[i];
    rp(i,1,n)
        cin>>s[i],
        s[i]=" "+s[i];
    dfs(1);
    cout<<anss<<"\n";
    return ;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int _=1;//cin>>_;
    while(_-->0)solve();
    return 0;
}
```
