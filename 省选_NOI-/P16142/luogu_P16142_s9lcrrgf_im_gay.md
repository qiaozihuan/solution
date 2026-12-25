首先，对于一个串 $s_i$，我们将它自己尽可能地匹配。容易发现，匹配后的 $s'_i$ 会变为 $\texttt{))...)((...(}$ 状物的字符串。我们记录 $(L,R,|s_i|)$ 表示 $s'_i$，其中 $L,R$ 分别表示 $\texttt{)},\texttt{(}$ 的数量。

> 为什么 $s'_i$ 是这种形态呢？考虑反证法，如果存在 $\texttt{(...)}$，则在中间部分找到第一个出现的 $\texttt{)}$，它左侧一个字符一定是 $\texttt{(}$，匹配即可。

为了把字符串拼接起来，对于一个 $(L,R,|s_i|)$，我们目前的“待匹配左括号数”$x$ 需要满足 $x \ge L$。在此基础上，$x \gets x-L+R$，并且得到 $|s_i|$ 的长度。

由此，我们设 $f_j$ 表示，当前字符串集合中，“待匹配左括号数”$x=j$ 对应的长度最大值。每轮 $(L,R,|s_i|)$ 转移为

$$f_{x-L+R} = \max(f_{x-L+R},f_x+|s_i|)$$

其中 $x \ge L$。但是你发现这样我们的答案和转移顺序有关，怎么办？

首先对于 $R \ge L$ 这些（第一组），它们会使 $x$ 变大，所以我们按 $L$ 递增去遍历，这样我们需要的“待匹配左括号数”可以一点点变大。

对于 $R<L$ 这些（第二组），它们会使 $x$ 变小。我们按 $R$ 递减去遍历，这样最后可以让 $x$ 落到 $0$。

> 注意如果是一维数组的话，第一组需要 $j$ 降序遍历，第二组需要 $j$ 升序遍历。

由于 $x \le \sum |s_i|$，代码复杂度为 $\mathcal O(n\sum |s_i|)$，实际常数可以小不少，但我懒得调上界了。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int V=9e4,N=V+5;
int n,C,f[N];
string s;
struct node{int L,R,len;};
vector<node>g1,g2;
bool cmp1(node a,node b){return a.L!=b.L?a.L<b.L:a.R>b.R;}
bool cmp2(node a,node b){return a.R!=b.R?a.R>b.R:a.L<b.L;}

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>s;
        int L=0,R=0,S=s.size();
        for(char c:s)
            if(c=='(')R++;
            else if(R)R--;
            else L++;
        if(R>=L)g1.push_back({L,R,S});
        else g2.push_back({L,R,S});
    }
    sort(g1.begin(),g1.end(),cmp1);
    sort(g2.begin(),g2.end(),cmp2);
    for(int i=1;i<=V;i++)f[i]=-1;
    for(auto&[l,r,S]:g1)for(int j=V-r-l;j>=l;j--)
        if(~f[j])f[j-l+r]=max(f[j-l+r],f[j]+S);
    for(auto&[l,r,S]:g2)for(int j=l;j<=V;j++)
        if(~f[j])f[j-l+r]=max(f[j-l+r],f[j]+S);
    cout<<f[0];
}
```
