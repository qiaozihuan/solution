首先根据[弱化版](https://www.luogu.com.cn/problem/P12200)的做法，取串长为 $n=7$，随出一组在 $(b_1,p_1)$ 下哈希值相同的字符串。根据生日悖论，期望随机 $O(\sqrt{p_1})$ 次。

然后考虑用上面随出的两个字符串作为字符集，取随机次数为 $m=35$（串长为 $245$），随出一组在 $(b_2,p_2)$ 下哈希值相同的字符串，显然这组字符串在 $(b_1,p_1)$ 下哈希值也相同，因为每一个长度为 $7$ 的子串哈希值都相同。根据生日悖论，期望随机 $O(\sqrt{p_2})$ 次。

可以简单的使用 `unordered_map` 维护，由于字符串都是随的，所以卡不了。平均时间复杂度 $O(n\sqrt{p_1}+nm\sqrt{p_2})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int strhash(const string &s, int b, int p) {
    int val = 0;
    for (int i = 0; i < s.length(); i++)
        val = (1ll * val * b + s[i] - 'a' + 1) % p;
    return val;
}
unordered_map<int,string>mp;
unordered_map<int,string>mp2;
mt19937 d(time(0));
int main(){
    int b1,p1,b2,p2;
    cin>>b1>>p1>>b2>>p2;
    string x="";
    while(1){
        x="";
        for(int i=1;i<=7;i++){
            x+=(char)(d()%26+97);
            
        }
        int z=strhash(x,b1,p1);
        if(mp.contains(z)&&mp[z]!=x){
            string y=mp[z];
            string k="";
            while(1){
                k="";
                for(int i=1;i<=35;i++){
                    k+=(d()%2?x:y);
                }
                int w=strhash(k,b2,p2);
                if(mp2.contains(w)&&mp[w]!=k){
                    cout<<k<<'\n'<<mp2[w];
                    return 0;
                }
                mp2[w]=k;
            }
        }
        mp[z]=x;
    }
}
```
