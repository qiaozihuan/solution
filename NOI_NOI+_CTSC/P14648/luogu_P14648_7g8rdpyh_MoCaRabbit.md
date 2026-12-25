神秘模拟赛塞神秘贪心题，不会贪心的我获得了 0 分，然后发现普及组小朋友把这题过了，区完了。

这种神秘随机区分贪心别来创我啊。

先把字符串放 Trie 树上考虑。

模拟赛题解里有三个结论。

第一个结论：我们要按照 DFS 序遍历这棵树。

第二个结论：TAB 只会在 Trie 树根节点使用。

第三个结论：遍历顺序是按子树的最大深度从小到大。

为什么？来感性理解一下。

切换相邻两个字符串的次数与第二个字符串的串长和两串的 LCP 有关。

按 DFS 序遍历，可以使 LCP 尽量大。还可以减少重复遍历。

此时，第二个结论就很显然了。

你跳几步再用 TAB，不如规定顺序，在根节点用 TAB。

第三个结论，考虑用一次 TAB 和不用 TAB 的贡献差。

就是两倍 LCP 减去上一个串的长度。

要使贡献最大化就应该按长度从小到大遍历。

然后模拟就行了。

创思人。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
int ch[1000010][26],lf[1000010],idx=1;
inline void insert(string s){
    int p=1;
    for(int i=0;i<s.size();i++){
        if(!ch[p][s[i]-'a']) ch[p][s[i]-'a']=++idx;
        p=ch[p][s[i]-'a'];
    }
    lf[p]=1;
}
vector<string>T;
int l[1000010];
inline void dfs(int x){
    for(int i=0;i<26;i++) if(ch[x][i]){
        dfs(ch[x][i]);
        l[x]=max(l[x],l[ch[x][i]]);
    }
    l[x]++;
}
string U;
inline void dfs2(int x){
    if(lf[x]) T.push_back(U);
    vector<pair<int,pair<char,int> > >s;
    for(int i=0;i<26;i++) if(ch[x][i]) s.push_back({l[ch[x][i]],{i+'a',ch[x][i]}});
    sort(s.begin(),s.end());
    for(int i=0;i<s.size();i++) U+=s[i].second.first,dfs2(s[i].second.second),U.pop_back();
}
signed main() {
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n; 
    int mxs=0;
    for(int i=1;i<=n;i++){
        string s;
        cin>>s;
        insert(s);
    } 
    dfs(1),dfs2(1);
    string ans;
    ans+=T[0]+"E";
    for(int i=1;i<n;i++){
        int k=0;
        for(int j=0;j<min(T[i-1].size(),T[i].size()) && T[i-1][j]==T[i][j];j++) k++;
        if(T[i].size()<T[i-1].size()+T[i].size()-2*k+1) ans+=T[i]+"E";
        else{
            ans+="T";
            for(int j=0;j<T[i-1].size()-k;j++) ans+="B";
            for(int j=k;j<T[i].size();j++) ans+=T[i][j];
            ans+="E";
        }
    }
    cout<<ans.size()<<"\n"<<ans;
    return 0;
}
```
