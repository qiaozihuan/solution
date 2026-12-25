bitset，bitset，bitset！

虽然标程是分块加 SAM，但是显然大家都不喜欢这么毒瘤的。注意到插入删除询问次数独立的都很少，并且字符集很少，考虑 bitset。我们维护每个字符在哪些位置上出现过，记 $i$ 字符出现在 $b_{i}$ 集合的位置，现有匹配串 $st$，维护当前仍然合法的起始点集合 $pos$，则有 $pos=pos \land (b_{st_i}>>i)$。

讲完了就好说了，前两个操作显然可以用位运算暴力，第二个就用我们上面的操作，时间复杂度是 $O(\dfrac{nT}{w}+\dfrac{nl}{w})$ 其中 $l=\max\limits_{i} \{\operatorname{len}(z_{i})\}$。

轻松最优解第二位，不知道第一位如何做到？

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int MN=1e6+15;
int q,op,x,y;
string st;
bitset<MN> bit[10],b1,b2,ret;

int main(){
    read(q);
    while(q--){
        read(op,x);
        if(!op){
            read(st);
            for(int i=0;i<10;i++){
                b1=(bit[i]>>x)<<x;
                bit[i]^=b1;
                bit[i]|=(b1<<st.length());
            }
            for(int i=0;i<st.length();i++){
                bit[st[i]-'0'][i+x]=1;
            }
        }else if(op==1){
            read(y);
            for(int i=0;i<10;i++){
                b1=(bit[i]>>x)<<x;
                bit[i]^=b1;
                b1=(b1>>y)<<x;
                bit[i]|=b1;
            }
        }else{
            read(y,st);
            if(st.length()>y-x){
                put(0);
                continue;
            }
            ret.set();
            for(int i=0;i<st.length();i++){
                ret=ret&(bit[st[i]-'0']>>i);
            }
            put(((ret>>x).count()-(ret>>(y-st.size()+1)).count()));
        }
    }
    return 0;
}
```
