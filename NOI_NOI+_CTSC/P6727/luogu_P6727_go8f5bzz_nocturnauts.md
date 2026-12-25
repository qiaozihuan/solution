给你 $n$ 个字符串和 $q$ 个模板，一个模板由若干小写字母和一个通配符 `∗` 组成，对于通配符，你可以把它替换成任意字符串（可以是空串），你需要对于每个模板，问与多少个字符串相同（每个字符串通配符代表的字符串可以不同）。

发现通配符是很不牛的。我们考虑把字符串转化掉，使得用普通的字符串匹配就可以解决问题。

考虑从插入通配符，翻转等变换方法入手。

对于每个文本串 $s_i$，全部转化为 $s_i + \text{*}+s_i$。

对于每个模板 $t_i$，我们将其以通配符为边界分成左右两个部分并将两个部分交换。

这样，我们注意到，如果某个模板可以和某个文本串相同，则更新后这个模板是新的文本串的一个子串，且只会是一个子串（只有一个通配符）。

于是我们把所有模板放进 AC 自动机匹配。

结果挂掉了。为什么会挂掉呢？

考虑到对于一个模板，它匹配的文本串是有长度限制的。文本串必须不能比它去掉通配符的长度还要短。

举个例子，显然模板 `p*p` 是不能匹配文本串 `p` 的。但是进行修改之后，两个串都变成 `p*p`，居然可以匹配上。

所以我们要在查询的时候体现长度限制。怎么体现呢？

考虑先在字典树上把每个点对应的串的长度（就是点的深度）维护好。

然后在查询时一直向上跳 fail 直到长度合法。再打上标记。

势能分析发现复杂度是对的。于是就做到线性了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+10;
int ch[N][30],vis[N],val[N],fail[N],idx[N],dep[N],n,q,tot;
string s,t[N];vector<int>e[N];
void insert(string s,int id){
    int len=s.size(),p=0;
    for(int i=0;i<len;++i){
        int c=s[i]-'a';
        if(s[i]=='*')c=26;
        if(!ch[p][c])ch[p][c]=++tot,dep[ch[p][c]]=dep[p]+1;
        p=ch[p][c];
    }idx[id]=p;
}
void build(){
    queue<int>q;
    for(int i=0;i<27;++i)if(ch[0][i])q.push(ch[0][i]);
    while(!q.empty()){
        int p=q.front();q.pop();
        for(int c=0;c<27;++c){
            if(ch[p][c])fail[ch[p][c]]=ch[fail[p]][c],q.push(ch[p][c]);
            else ch[p][c]=ch[fail[p]][c];
        }
    }
    for(int i=1;i<=tot;++i)e[fail[i]].push_back(i);
}
void qry(string s){
    int len=s.size(),p=0;
    for(int i=0;i<len;++i){
        int c=s[i]-'a';
        if(s[i]=='*')c=26;
        p=ch[p][c];
        while(dep[p]>len/2+1)p=fail[p];
        //模式串长度不会比文本串长度长。
        ++val[p];
    }
}
void dfs(int u){
    vis[u]=val[u];
    for(auto v:e[u]){
        dfs(v);
        vis[u]+=vis[v];
    }
}
signed main(){
    ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;++i){
        cin>>t[i];t[i]=t[i]+"*"+t[i];
    }
    for(int i=1;i<=q;++i){
        cin>>s;
        string S="",T="";
        bool f=0;
        for(auto c:s){
            if(c=='*'){
                f=1;continue;
            }
            if(!f)S+=c;
            else T+=c;
        }
        s=T+"*"+S;
        insert(s,i);
    }
    build();
    for(int i=1;i<=n;++i)qry(t[i]);
    dfs(0);
    for(int i=1;i<=q;++i)cout<<vis[idx[i]]<<'\n';
    return 0;
}
```
