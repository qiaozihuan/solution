[P5028 Annihilate ](https://www.luogu.com.cn/problem/P5028)

首先揣摩一番，真不错，好一个卡空间，出题人真是心思细腻啊。

仔细一想，出题人远远没有你想象的那么简单，它不仅卡掉了后缀自动机，他甚至不让你用 ST 表。

多个串求后缀数组，一个一个建立显然不现实（超时大礼包），那么我们就全部拼接在一起，来一个大锅菜。

那么，前面偷懒了，统计答案可就没那么好过了。

我们遍历整个后缀数组，对于任意两串的最长公共前缀，我们必须要取目前遍历到的 $height$ 数组最小值；对于每次遍历到一个串的某个字符，要给当前串的最小长度数组重新赋极大值，因为接下来的操作与前一个该串元素所构成的后缀无关，只与新遍历到的该串元素构成的后缀有关；对于每两个串之间产生的答案，我们统一取最大值。

这样思路就了然了，见代码：

```cpp
#include "bits/stdc++.h"
using namespace std;
const int Len = 1e6 + 55 , Inf = 1e9;
int height[Len],id[Len],rk[Len],sa[Len],cnt[Len],px[Len],odrk[Len],p,ID[Len],lst[Len],Minn[55],Ans[55][55];
int n,m;
char s[Len],ss[Len];
bool cmp(int x,int y,int w){return odrk[x] == odrk[y] && odrk[x + w] == odrk[y + w];}
int main(){
    int x = 1;
    int T;
    scanf("%d",&T);
    for(int j = 1 ; j <= T ; j ++){
        scanf("%s",ss + 1);
        int lenss = strlen(ss + 1);
        for(int i = 1 ; i <= lenss ; i ++){
            s[++ n] = ss[i];//拼接
            ID[n] = j;
        }
        while('a' <= x && x <= 'z') x++;
        s[++ n] = char(x);
        x ++;
    }
    //sa
    m = max(300 , n);
    for(int i = 1 ; i <= n ; i ++) ++ cnt[rk[i] = s[i]];
    for(int i = 1 ; i <= m ; i ++) cnt[i] += cnt[i - 1];
    for(int i = n ; i >= 1 ; i --) sa[cnt[rk[i]] --] = i;
    for(int w = 1 ; ; w <<= 1 , m = p){
        p = 0;
        for(int i = n ; i > n - w ; i --) id[++ p] = i;
        for(int i = 1 ; i <= n ; i ++) if(sa[i] > w) id[++ p] = sa[i] - w;
        memset(cnt , 0 , sizeof cnt);
        for(int i = 1 ; i <= n ; i ++) ++ cnt[px[i] = rk[id[i]]];
        for(int i = 1 ; i <= m ; i ++) cnt[i] += cnt[i - 1];
        for(int i = n ; i >= 1 ; i --) sa[cnt[px[i]] --] = id[i];
        memcpy(odrk , rk , sizeof(rk));
        p = 0;
        for(int i = 1 ; i <= n ; i ++) rk[sa[i]] = cmp(sa[i - 1] , sa[i] , w) ? p : ++ p;
        if(p == n){
            for(int i = 1 ; i <= n ; i ++) rk[sa[i]] = i;
            break;
        }
    }  
    //lcp
    for(int i = 1 , len = 0 ; i <= n ; i ++){
        if(rk[i] == 1) continue;
        if(len) len --;
        while(s[i + len] == s[sa[rk[i] - 1] + len]) len ++;
        height[rk[i]] = len;
    }
    
    for(int i = 1 ; i <= T ; i ++) {
        Minn[i] = Inf;
        for(int j = 1 ; j <= T ; j ++) Ans[i][j] = 0;
    }//初始化
    for(int i = 1 ; i <= n ; i ++) {
        int irui = ID[sa[i]];
        if(irui){
            for(int j = 1 ; j <= T ; j ++){
                Minn[j] = min(Minn[j] , height[i]);
                if(Minn[j] == Inf || irui == j) continue;
                Ans[irui][j] = max(Ans[irui][j] , Minn[j]);
                Ans[j][irui] = Ans[irui][j];
            }
            Minn[irui] = Inf;
        }
    }
    for(int i = 1 ; i <= T ; i ++){
        for(int j = 1 ; j <= T ; j ++) if(i != j) printf("%d ",Ans[i][j]);
        puts("");
    }
    return 0;
}
```
