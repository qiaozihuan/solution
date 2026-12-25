首先观察到 $Q$ 的长度不能大于 $\lfloor\frac 32n\rfloor$，那么容易往两种方向联想。

- 每两个数，用三个数来表示。
- 较少的数，用两位数来表示，否则用一位数。

首先看第一种想法，容易手玩得到两位的对应情况：

|原来的代码|生成的代码|
|:---:|:---:|
|$00$ |$010$|
|$11$ |$101$|
|$01$ |$011$|
|$10$ |$110$|

这样可以做到每三位不相同。对于偶数的情况很好办，但对于奇数来说，这种方法做不到总长的要求，所以考虑另外一种想法。

首先考虑生成序列的问题，先统计出原串中间两个数各自有多少个，将较少的那个定为“双倍字符”，如果原序列中间出现和他一样的数，那么放进去两遍，这样总长显然达到要求。接着考虑，对于相邻两位，放进去相反的字符，表示这是不同的位，这样就达到了辨认原来字符的要求。

但是这样解码出来会有完全相反的两种情况，因此，我们不妨让生成序列的第一位直接说原来序列的第一位，就有效避免了这一问题。

解码直接按照生成的方式模拟，首先取出第一位，遍历每一位，如果下一位和这一位相同，说明是较少的字符，不然就是多的那个字符。而这个字符是什么可以通过第一位是什么推出来，因为第一位的值我们知道，所以如果给你的序列中第一位和第二位数值相同，说明第一位是较少的那个字符，反之就是较多的字符。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
int T,r,n;
string s;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>T>>r;
    if(r==1){
        while(T--){
            cin>>n>>s;
            s=" "+s;
            int cnt0=0,cnt1=0;
            for(int i=1;i<=n;i++){
                if(s[i]=='0') cnt0++;
                else cnt1++;
            }
            char c;
            if(cnt0<=cnt1) c='0';
            else c='1';
            string ans="";
            char tmp;
            if(s[1]=='0') tmp=1;
            else tmp=0;
            for(int i=1;i<=n;i++){
                tmp^=1;
                ans.push_back(tmp+'0');
                if(s[i]==c) ans.push_back(tmp+'0');
            }
            cout<<ans.size()<<'\n'<<ans<<'\n';
            cout.flush();
        }
    }else{
        while(T--){
            int m;
            cin>>m>>s;
            s=" "+s;
            if(m==1){
                cout<<1<<'\n'<<s[1]<<'\n';
                cout.flush();
                continue;
            }
            string ans="";
            char c;
            int i;
            ans.push_back(s[1]);
            if(s[1]==s[2]) c=s[1],i=3;
            else c=(s[1]=='0'?'1':'0'),i=2;
            char d=(c=='0'?'1':'0');
            while(i<=m){
                if(i+1<=m&&s[i]==s[i+1]){
                    ans.push_back(c);
                    i+=2;
                }else{
                    ans.push_back(d);
                    i+=1;
                }
            }
            cout<<ans.size()<<'\n'<<ans<<'\n';
            cout.flush();
        }
    }
    return 0;
}
/*
3 2
1
0
3
101
8
01001101
*/

```
