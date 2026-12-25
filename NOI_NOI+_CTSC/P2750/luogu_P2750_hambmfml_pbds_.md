因为这题涉及到单词与编码的转换，先考虑一个子问题：统计合法的单词个数。

考虑从 `a` 到 `y` 依次往里面填字母。考虑一个已经填了部分字母的状态，因为每行每列必须是单调递增的，所以每行已经填上字母的位置一定是一个前缀。并且下面的行填的字母数量一定不会多于上面的行，否则说明有一格填上了而这一格上面一格还没有填上，则上面一格一定会填一个比这一格字母大的字母，矛盾。于是就可以 DP 了，设 $f_{a,b,c,d,e}$（$0\le e\le d\le c\le b\le a\le5$）表示一共填了 $a+b+c+d+e$ 个字母，第 $1\sim5$ 行分别填了 $a,b,c,d,e$ 个字母的方案数，转移很简单，枚举最后一次是在哪一行填的字母即可。初始状态为 $f_{0,0,0,0,0}=1$，最后 $f_{5,5,5,5,5}$ 就是答案。算出合法单词数为 $701149020$，虽然并没有什么用。

回到本题，先考虑如何把单词转换成编码，有个很直接的思路就是算出字典序比这个单词小的合法单词个数，然后加上 $1$ 即可。如何求字典序比某个单词小的合法单词个数呢？回顾字典序的定义，两个长度相同的字符串 $s$ 和 $t$，定义 $s$ 字典序小于 $t$ 当且仅当存在一个位置使得 $s$ 和 $t$ 在这个位置之前每个字符都相同，并且 $s$ 这个位置的字符的字典序小于 $t$ 这个位置的字符，因此我们可以枚举这个位置，问题就转变为了求以指定前缀开头的合法单词个数。这个非常简单，只需要在 DP 里面把不合法（会导致前缀不匹配）的情况删掉即可。

然后是编码转换成单词。很直接的思路就是从前往后按位确定单词的字符，枚举某一位的字符，如果合法单词数超过了编码，那么这一位就确定了，往后枚举即可。那么问题还是求以指定前缀开头的合法单词个数，和把单词转换成编码类似直接求即可。时间复杂度理论上是 $O(4^nn^{4.5})$ 的（$n=5$ 为矩阵大小，单词长度 $O(n^2)$，每一位枚举前缀 $O(n^2)$，DP 合法状态数分析一下是 $\binom{2n}{n}=O(\frac{4^n}{\sqrt{n}})$，转移 $O(n)$），反正能过就是了。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
ll f[15][15][15][15][15];
int s[35],t[35];
bool can(int l,int p){
    return s[p]==l||s[p]==0;
}
int cnt=0;
ll solve(){
    memset(f,0,sizeof(f));
    for(int a=0;a<=5;a++){
        for(int b=0;b<=a;b++){
            for(int c=0;c<=b;c++){
                for(int d=0;d<=c;d++){
                    for(int e=0;e<=d;e++){
                        cnt++;
                        if(a+b+c+d+e==0){
                            f[a][b][c][d][e]=1;
                            continue;
                        }
                        int u=a+b+c+d+e;
                        if(a>b&&can(u,a))f[a][b][c][d][e]+=f[a-1][b][c][d][e];
                        if(b>c&&can(u,b+5))f[a][b][c][d][e]+=f[a][b-1][c][d][e];
                        if(c>d&&can(u,c+10))f[a][b][c][d][e]+=f[a][b][c-1][d][e];
                        if(d>e&&can(u,d+15))f[a][b][c][d][e]+=f[a][b][c][d-1][e];
                        if(e>0&&can(u,e+20))f[a][b][c][d][e]+=f[a][b][c][d][e-1];
                    }
                }
            }
        }
    }
    return f[5][5][5][5][5];
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cout<<solve()<<' '<<cnt;
    char T;
    cin>>T;
    if(T=='N'){
        ll v;
        cin>>v;
        ll ans=0;
        for(int i=1;i<=25;i++){
            for(int j=1;j<=25;j++){
                s[i]=j;
                ll w=solve();
                if(ans+w>=v)break;
                ans+=w;
            }
        }
        for(int i=1;i<=25;i++)cout<<(char)(s[i]+64);
    }
    if(T=='W'){
        char c;
        for(int i=1;i<=25;i++)cin>>c,t[i]=c-64;
        ll ans=1;
        for(int i=1;i<=25;i++){
            for(int j=1;j<t[i];j++){
                s[i]=j;
                ans+=solve();
            }
            s[i]=t[i];
        }
        cout<<ans;
    }
}
```
