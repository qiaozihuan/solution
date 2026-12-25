\***~~。。。好题。。。~~***

进入正题。

这道题我们要愉快的卡哈希，不过幸甚至哉的，我们知道进制和模数。

虽然这道题一眼看不到 BFS ~~（实际上也没有 BFS）~~，但是我们可以借鉴双向 BFS 的思路。

首先，这题肯定是 $|S|$ 越小越难做，所以，我们直接令 $S$ 和 $T$ 后面的字符相同，这样，我们就得到了一个 $|S|$ 固定为 $50$ 的问题了。

接下来，由于生日悖论，我们知道，当我们随机的数量远超过 $mod$ 时，几乎一定会有一个字符串能撞库。

~~然后我们就可以开始愉快地枚举了——才怪！~~ 由于注意到 $mod$ 可以飙到 $10^{9}+9$，所以如果暴力枚举，我们必然会 TLE。

这时，聪明的同学已经注意到了，我们可以生成 $2 \times 10^{5}$ 个前缀和 $2 \times 10^{5}$ 个后缀，然后就完爆 $mod$ 了。

但是当然，这些前缀和后缀不能直接暴力匹配，要不然就白干了。

我们注意到，因为长度都是 $25$，所以说我们可以用 $hash_{front} \times base^{25}+hash_{back}$ 来计算后缀的值，因为这里后缀的位置更简单，所以我们把后缀扔进关联容器，然后拿着前缀找。

至此本题做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
random_device rd;
mt19937 gen(rd());
uniform_int_distribution<int> dis(1,26);
const int M=200005;
int base,mod;
string s;
string a[M],b[M];
string makes(){
    string s;
    for(int i=1;i<=25;i++){
        s+='a'+dis(gen)-1;
    }
    return s;
}
ull bm[55];
ull mh(const string s){
    ull res=0;
    for(char i:s){
        res=(res*base+i)%mod;
    }
    return res;
}
unordered_map<ull,int> se;
ull T;
string l;
int main(){
    cin>>base>>mod;
    cin>>s;
    l=s.substr(50);
    s=s.substr(0,50);
    bm[0]=1;
    for(int i=1;i<=50;i++){
        bm[i]=bm[i-1]*base%mod;
    }
    T=mh(s);
    for(int i=1;i<=M-5;i++){
        a[i]=makes();
        b[i]=makes();
        se[mh(b[i])]=i;
    }
    for(int i=1;i<=M-5;i++){
        ull ha=mh(a[i]);
        ull n=(T+mod-ha*bm[25]%mod)%mod;
        if(se[n]){
            cout<<a[i]<<b[se[n]]<<l;return 0;
        }
    }
    return 0;
}
```
