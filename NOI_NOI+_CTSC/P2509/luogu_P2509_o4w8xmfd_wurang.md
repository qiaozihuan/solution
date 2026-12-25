这题有几个比较重要的点：

- `IF ... ELSE` 两个分支中均初始化了某个变量，相当于初始花了某个变量。
- 如果 `IF` 或 `ELSE` 语句中 `RETURN` 了，那么后面的代码不会再运行，可以当成定义了所有变量。
- `IF ... ELSE` 两个分支中均 `RETURN` 了，相当于`RETURN` 了。

弄清楚这几点后这题就只有下位蓝了。

接下来讲几个重点。

### `IF`

递归实现，注意维护初始化变量的集合与 `RETURN` 的状态，当同时存在 `IF` 与 `ELSE` 时通过按位与合并即可。

### `initialized`

对于某个语句，从开头扫到结尾，如果对于某个字符左边和右边都是空格，那么这必然是一个变量，查询是否定义过即可。

### `RETURN`

对于 `RETURN`，这里记为 $vis_{26}$，更新标记的值即可。

### 不可到达的 `IF`

仍然需要递归，否则后面的 `ELSE` 及 `END IF` 很难处理。

:::success[tips]

- 结尾的 `\r` 用 `getline(cin, s);if (!s.empty() && s.back() == '\r') s.pop_back();` 处理即可。
- 状态可以用 `bitset` 存，个人认为传参时比较容易，而且还可以直接按位与。
:::

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long

#define _ 300005
using namespace std;
inline int rd(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}

string s;
int tot;

bool check(string ss)
{
    if(s.size() < ss.size()) return 0;
    for(int i = 0; i < ss.size(); i++) if(s[i] != ss[i]) return 0;
    return 1;
}

void initialized(bitset <27> vis) // 检查是否未初始化
{
    s = s + " "; // 末尾添加空格
    bool ccc[26] = {}; // 按字母顺序
    for(int i = 1; i < s.size() - 1; i++) if(s[i-1] == ' ' && s[i+1] == ' ' && ('A' <= s[i] && s[i] <= 'Z') && !vis[s[i]-'A']) ccc[s[i]-'A'] = 1; // 判断是否是变量且未定义
    for(int i = 0; i < 26; i++)
        if(ccc[i]) printf("Line %lld: variable %c might not have been initialized\n", tot, char('A' + i));
}

bitset<27> ELSE(bitset <27> vis);

bitset<27> IF(bitset <27> vis)
{   
    bitset <27> awa = vis; // 记录初始状态
    while(getline(cin, s))
    {
        if (!s.empty() && s.back() == '\r') s.pop_back();
        tot++;
        if (check("ELSE")) // 如果同时存在，按位与合并
        {
            if(vis[26]) vis.set();
            awa = vis & ELSE(awa); // IF 的状态与 ELSE 的状态
            break;
        }
        else if(check("END IF")) break;
        else if(vis[26]) // 不可达
        {
            printf("Line %lld: unreachable code\n", tot);
            if(check("IF")) vis = IF(vis); // 仍递归
        }
        else
        {
            initialized(vis);
            if(check("RETURN")) vis[26] = 1;
            else if(check("IF")) vis = IF(vis);
            else vis[s[0]-'A'] = 1;
        }
    }
    return awa; // 若 IF/ELSE 没有同时存在，那么用传进来时的参数
}

bitset<27> ELSE(bitset <27> vis) // 逻辑与 IF 相等
{
    while(getline(cin, s))
    {
        if (!s.empty() && s.back() == '\r') s.pop_back();
        tot++;
        if(check("END IF")) break;
        else if(vis[26]) 
        {
            printf("Line %lld: unreachable code\n", tot);
            if(check("IF")) vis = IF(vis);
        }
        else
        {
            initialized(vis);
            if(check("RETURN")) vis[26] = 1;
            else if (check("IF")) vis = IF(vis);
            else vis[s[0]-'A'] = 1;
        }
    }
    
    if(vis[26]) vis.set();
    return vis;
}

signed main() 
{
    bitset <27> vis;
    cin >> s; // 把 PARAM 处理掉
    getline(cin, s);if (!s.empty() && s.back() == '\r') s.pop_back();tot++;
    for(char i : s)
        if('A' <= i && i <= 'Z') vis[i - 'A'] = 1; // 处理定义的字母
    while(getline(cin, s)) // 逻辑同 IF
    {
        if (!s.empty() && s.back() == '\r') s.pop_back();
        tot++;
        if(vis[26]) 
        {
            printf("Line %lld: unreachable code\n", tot);
            if(check("IF")) vis = IF(vis);
        }
        else
        {
            initialized(vis);
            if(check("RETURN")) vis[26] = 1;
            else if (check("IF")) vis = IF(vis);
            else vis[s[0]-'A'] = 1;
        }
    }

    return 0;
}
```
:::
