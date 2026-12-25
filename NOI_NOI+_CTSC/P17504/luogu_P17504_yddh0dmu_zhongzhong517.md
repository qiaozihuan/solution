先说明一下，此做法需要大力卡常才能通过本题。

首先，由于 $|s_1|\le|s_2|\le\dots\le|s_n|$，所以长度 $len$ 无非就只有以下三种情况：
- $len\le |s_i|\le |s_j|$
- $|s_i|\le len\le |s_j|$
- $|s_i|\le|s_j|\le len$

所以直接分情况讨论就行了。

### $len\le |s_i|\le |s_j|$ 时
很明显，选出来的字符串既是 $s_i$ 的前缀也是 $s_j$ 的后缀。所以记录每个字符串的所有后缀的哈希值，存进 map 中，再从前往后枚举 $s_i$，先把 $s_i$ 的后缀删掉，再统计所有前缀的出现次数，全加起来。
### $|s_i|\le len\le |s_j|$ 时
这也是最难的一种情况，画个图就会发现这东西的后缀一定是 $s_j$ 的一个 border，然后前面的东西就是 $s_i$。一样的先开一个 map 记录下来，枚举 border，然后记录每个删除 border 的后面那个串之后得到的字符串的后缀，然后统计答案的时候就直接查询整串就可以了。

但是这东西最坏是 $O(n^2)$ 的，所以需要一顿玄学优化。首先，有很多记录的是没有用的，只有有那个长度再记录，所以枚举长度的时候只用枚举前面出现过的，由于长度单调不降，所以可以直接开一个 vector 存下来。然后众所周知 map 的时间复杂度和 map 中的元素个数有关，而这里面会有很多元素，所以按长度分类开 $10^6$ 个 map 就能快到飞起。最后提醒一下，**不要用模数哈希，更不要双哈希，必须使用 unsigned long long 自然溢出，不然超时！**

### $len\le|s_i|\le|s_j|$ 时
还算可以，一定由一个 $s_i$ 的 border + $s_i$ 除去 border 的后缀 + $s_j$ 的border 构成，其中 $s_i$ 除去 border 的后缀也一定是 $s_j$ 除去 border 的前缀。所以存 map 的时候枚举每个 border，将除去 border 的前缀记录下来，算答案的时候枚举 border，加上去除 border 的后缀的出现次数就可以了。可能有点绕，可以借助代码理解。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#include <ext/pb_ds/assoc_container.hpp>
using namespace __gnu_pbds;
#define int unsigned
vector<unsigned long long> h1[1000005];
unsigned long long p1[1000005];
int n, len[1000005], nxt[1000005];
string s[1000005];
map<unsigned long long, int> mpl[1000005];
__inline unsigned long long get_hash(int id, int l, int r){
    return h1[id][r] - h1[id][l - 1] * p1[r - l + 1];
}
signed main(){
    cin >> n;
    p1[0] = 1;
    for(int i = 1; i <= 1e6; i++)p1[i] = p1[i - 1] * 239;
    for(int i = 1; i <= n; i++){
        cin >> s[i];
        len[i] = s[i].size();
        h1[i].reserve(len[i] + 1);
        h1[i][0] = 0;
        s[i] = " " + s[i];
        for(int j = 1; j <= len[i]; j++) h1[i][j] = h1[i][j - 1] * 239 + s[i][j];
    }
   gp_hash_table<unsigned long long, int> mp;
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= len[i]; j++) mp[get_hash(i, j, len[i])]++;
    }
    long long ans = 0;
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= len[i]; j++) mp[get_hash(i, j, len[i])]--;
        for(int j = 1; j <= len[i]; j++) ans += mp[get_hash(i, 1, j)];
    }
    mp.clear();
    for(int i = 1; i <= n; i++){
        for(int j = 2, k = 0; j <= len[i]; j++){
            while(k && s[i][j] != s[i][k + 1]) k = nxt[k];
            if(s[i][j] == s[i][k + 1]) k++;
            nxt[j] = k;
        }
        int tmp = len[i];
        while(tmp){
            mp[get_hash(i, 1, len[i] - tmp)]++;
            tmp = nxt[tmp];
        }
    }
    for(int i = 1; i <= n; i++){
        for(int j = 2, k = 0; j <= len[i]; j++){
            while(k && s[i][j] != s[i][k + 1]) k = nxt[k];
            if(s[i][j] == s[i][k + 1]) k++;
            nxt[j] = k;
        }
        int tmp = len[i];
        while(tmp){
            mp[get_hash(i, 1, len[i] - tmp)]--;
            tmp = nxt[tmp];
        }
        tmp = len[i];
        while(tmp){
            ans += mp[get_hash(i, tmp + 1, len[i])];
            tmp = nxt[tmp];
        }
    }
    vector<int> v;
    for(int i = 1; i <= n; i++){
        for(int j = 2, k = 0; j <= len[i]; j++){
            while(k && s[i][j] != s[i][k + 1]) k = nxt[k];
            if(s[i][j] == s[i][k + 1]) k++;
            nxt[j] = k;
        }
        int tmp = len[i];
        while(tmp){
            int x = v.size();
            for(int k = 0; k < x; k++){
                int j = v[k];
                if(j > len[i] - tmp) break;
                mpl[j][get_hash(i, len[i] - tmp - j + 1, len[i] - tmp)]++;
            }
            tmp = nxt[tmp];
        }
        if(len[i] != len[i - 1]) v.push_back(len[i]);
    }
    v.clear();
    for(int i = 1; i <= n; i++){
        for(int j = 2, k = 0; j <= len[i]; j++){
            while(k && s[i][j] != s[i][k + 1]) k = nxt[k];
            if(s[i][j] == s[i][k + 1]) k++;
            nxt[j] = k;
        }
        int tmp = len[i];
        while(tmp){
            int x = v.size();
            for(int k = 0; k < x; k++){
                int j = v[k];
                if(j > len[i] - tmp) break;
                mpl[j][get_hash(i, len[i] - tmp - j + 1, len[i] - tmp)]--;
            }
            tmp = nxt[tmp];
        }
        if(len[i] != len[i - 1]) v.push_back(len[i]);
        ans += mpl[len[i]][get_hash(i, 1, len[i])];
    }
    cout << ans;
    return 0;
}
```
