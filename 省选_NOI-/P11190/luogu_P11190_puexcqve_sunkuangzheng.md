非回文串的长度一定不是 $1$，考虑让字符两两配对以最大化 $k$ 的值，当然这不一定能做到。

我们希望配对完剩下的字符尽量少，所以不难想到每次取出现次数前两多的两个字符 $(x,y)$ 配对。

最终剩余的字符应当是若干个 $a$，回滚掉最后一次操作 $(b,c)$。记现在没有被选择的位置集合为 $S$。

- 如果 $b \ne a,c \ne a$，那么由于 $b,c$ 均只在 $S$ 中出现一次，$S$ 一定不回文。
- 否则不妨设 $c = a$。如果现在 $S$ 是回文的，则其回文中心一定是 $b$。考虑任选一个配对 $(x,y)$。
     - 如果 $x \ne a,y \ne a$，直接将一个 $S$ 里的 $a$ 扔进配对 $(x,y)$。
     - 否则假设 $x = a$。根据 $x$ 与 $b$ 的位置关系，交换 $x$ 与 $S$ 开头/结尾的 $a$。
     - 操作完后 $S$ 和 $(x,y)$ 都不是回文的。

容易证明这样构造的最优性。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 13.10.2024 17:04:48
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
using namespace std;
int T,n,C; string s;
void los(){
    cin >> n >> s;
    vector<vector<int>> ct(26,vector<int>(0)),as; vector<int> id(n,-1);
    for(int i = 0;i < n;i ++) ct[s[i] - 'a'].push_back(i);
    for(int ro = 0;;ro ++){
        vector<int> p(26); iota(p.begin(),p.end(),0);
        sort(p.begin(),p.end(),[&](int x,int y){return ct[x].size() > ct[y].size();});
        int a = p[0],b = p[1];
        // debug(a,b);
        if(!ct[a].size()) break;
        if(ct[a].size() && ct[b].size()){
            int x = ct[a].back(); ct[a].pop_back();
            int y = ct[b].back(); ct[b].pop_back();
            id[x] = id[y] = ro; as.emplace_back(vector<int>{x,y});
        }else{
            assert(ct[a].size());
            if(!ro) return cout << "Shuiniao\n",void();
            auto lt = as.back(); as.pop_back();
            for(int x : lt) id[x] = -1; vector<int> pos; string t;
            for(int i = 0;i < n;i ++) if(id[i] == -1) pos.push_back(i),t += s[i];
            if(t == string(t.rbegin(),t.rend())){
                int fg = 0,p = pos[pos.size() / 2];
                for(int j = 0;j < n;j ++){
                    if(id[j] != -1){
                        int x = as[id[j]][0],y = as[id[j]][1];
                        if(s[x] - 'a' != a && s[y] - 'a' != a){
                            as[id[j]].push_back(pos.back()),pos.pop_back();
                            as.emplace_back(pos);
                        }else{
                            if(s[x] - 'a' != a) swap(x,y);
                            if(x <= p){
                                int r = pos.back(); pos.pop_back(),pos.push_back(x);
                                as[id[j]] = {y,r},as.emplace_back(pos);
                            }else{
                                int r = pos.front(); pos.erase(pos.begin()),pos.push_back(x);
                                as[id[j]] = {y,r},as.emplace_back(pos);
                            }
                        }
                        fg = 1; break;
                    }
                }
                if(!fg) return cout << "Shuiniao\n",void();
                else break;
            }else{
                as.emplace_back(pos); break;
            }
        }
    }
    for(int i = 0;i < as.size();i ++) sort(as[i].begin(),as[i].end());
    cout << "Huoyu\n" << as.size() << "\n";
    for(auto x : as){
        cout << x.size() << " ";
        for(int i : x) cout << i + 1 << " ";
        cout << "\n";
    }
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    for(cin >> C >> T;T --;) los();
}   
```
