这题怎么还能交题解？来水一篇。

---

先把线性基求出来，尝试用线性基中的数构造给定的数字 $num$，这里线性基数组定义为 $b$，长度为 $l$，从高到低依次为 $b_1,b_2,\cdots b_l$，并考虑 $num$ 在线性基可以构造的所有数字中的排名。

定义一个 $tmp$ 初值设为 $0$。从高到低遍历线性基。设当前遍历到的数字为 $b_i$ 如果 $num$ 需要异或它则判断 $tmp$ 异或它会不会变大，如果会，则 $num$ 的值至少高于线性基可以构造的 $2^{l-i}$ 个数字的值，最后 $tmp$ 和 $num$ 均异或 $b_i$。对于 $num$ 不需要异或 $b_i$ 的情况也是同理。

线性基主动忽略了 $2^{n-l}$ 个 $0$ 输出答案的时候要乘上。由于其要求的是 $num$ 第一次出现的下标而非 $num$ 大于多少数字，前面乘完后还要 $+1$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 100010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
const ll mod = 10086;
int n,a[N],b[N],lb,num;
int ans,p[N];

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;p[0] = 1;
    for(int i = 1;i <= n;++i)cin >> a[i],p[i] = (p[i-1]<<1)%mod; 
    cin >> num;
    // 构造线性基
    while(1){
        int tmp = 0;bool flag = 0;
        for(int i = 1;i <= n;++i){
            if(!a[i])continue;
            flag = 1;
            tmp = max(tmp,a[i]);
        }
        if(!flag)break;
        for(int i = 1;i <= n;++i)a[i] = min(a[i],a[i]^tmp);
        b[++lb] = tmp;
    }
    // 线性基求值
    int tmp = 0;
    for(int i = 1;i <= lb;++i){
        if((num^b[i])<num){
            num ^= b[i];
            if((tmp ^ b[i]) > tmp)ans += p[lb-i];
            tmp ^= b[i];
        }else{
            if((tmp ^ b[i]) < tmp)ans += p[lb-i];
        }
        ans %= mod;
    }
    cout << ((ans)*p[n-lb]+1+mod)%mod;
    return 0;
}
```
