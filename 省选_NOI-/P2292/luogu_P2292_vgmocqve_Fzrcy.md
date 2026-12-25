考虑动态规划，设 $f_i$ 表示 $s[1,i]$ 是否能被理解，则 $f_j$（$j<i$）能转移到 $f_i$ 上当且仅当 $s[j+1,i]$ 是字典 $D$ 的一个单词。

直接暴力枚举肯定不能过，所以考虑用 AC 自动机维护信息，节点 $u$ 建立字典树上 $u$ 代表的字符串 $s$ 的后缀长度集合 $S$，满足 $s$ 的长度为 $e$（$e\in S$）的后缀是字典 $D$ 中的单词，在 dp 时顺便维护当前在自动机的位置即可，单次查询的时间复杂度 $O(20|t|)$，还需要优化，由于在求 $f_i$ 的值时最远只会用到 $f_{i-20}$ 的值，所以直接状压维护最后 $20$ 个 $f_i$ 的值即可，单次查询的时间复杂度线性。

```cpp
// qwq
#include <bits/stdc++.h>
#define inl inline
#define RG register
#define R RG int
using namespace std;
constexpr int N=1e4+2,M=2e6+2;
using ui=unsigned int;
ui f[N]; char s[M]; int n,m;
int ch[N][26],fail[N],len[N],cnt=1;
void ins(char* s,R len){
    R u=1;
    for(R i=1,c;i<=len;i++)
        (!ch[u][c=s[i]-'a'])&&(ch[u][c]=++cnt),
        u=ch[u][c];
    f[u]|=1u<<len-1;
}
void build(){
    for(R i=0;i<26;i++)ch[0][i]=1;
    queue<int>q;q.push(1);
    while(!q.empty()){
        int u=q.front();q.pop();f[u]|=f[fail[u]];
        for(R i=0;i<26;i++)
            if(!ch[u][i])ch[u][i]=ch[fail[u]][i];
            else fail[ch[u][i]]=ch[fail[u]][i],q.push(ch[u][i]);
    }
}
void sol(){
    scanf(" %s",s+1); ui now=1;
    int u=1,len=strlen(s+1),ans=0;
    for(R i=1;i<=len;i++){
        u=ch[u][s[i]-'a'];
        if(now&f[u])now=now<<1|1,ans=i;
        else now=now<<1;
    }
    cout<<ans<<'\n';
}
int main(){
    scanf("%d %d",&n,&m);
    for(R i=1;i<=n;i++)
        scanf(" %s",s+1),
        ins(s,strlen(s+1));
    build();
    while(m--)sol();
    return 0;
}
```
