神秘搜索题，直接做就做完了。

观察这个双向操作，显然每个元素属于一个互相可达的等价类，然后你就不会了，故写个暴搜。

搜所有长度 $\le 7$ 的串，把互相可达的缩一起划分成等价类之后，发现每个等价类最短元素长度都 $\le 4$，设最短元素中字典序最小的为等价类代表元。

这个搜索可以直接用 bfs，发现互相可达的连边，最后对每个连通块再 bfs。

然后就猜不会有更长最小长度的等价类，用 map 标记所有长度 $\le 5$ 的串所属等价类的代表元，对输入的字符串，不断把后五个替换为代表元，即可找到原串等价类代表元。

输出时只需判断代表元是否相等，时间复杂度 $O(\sum len\operatorname{log})$，空间复杂度 $O(V^5)$（其中 $V=4$）。

```cpp
#include<bits/stdc++.h>
using namespace std;
map<string,string> mp={}; // 请自行打表
map<char,char> mp2={{'A','1'},{'C','2'},{'G','3'},{'T','4'}};
int n; string s[105];
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        string t; cin>>t;
        for(char c:t) s[i].push_back(mp2[c]);
        while(s[i].length()>=5){
            string tmp="";
            for(int j=1;j<=5;j++) tmp+=s[i].back(),s[i].pop_back();
            reverse(tmp.begin(),tmp.end()),tmp=mp[tmp];
            s[i]+=tmp;
        }
        s[i]=mp[s[i]];
    }
    for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){
        cout<<(s[i]==s[j]);
        if(j==n) cout<<'\n';
    }
    return 0;
}
```
