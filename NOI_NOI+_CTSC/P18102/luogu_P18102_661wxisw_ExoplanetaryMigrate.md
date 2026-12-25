比较脑电波的题目。

几个观察：

- 一堆 $1$ 可以变成一堆 $0$ 和（可能）一个 $1$。
- 一堆 $0$ 可以变成一个或两个 $0$。
- 很多操作都没用，事实上只有 $11$、$00$、$1001$ 是必要的，因为其他操作要么做不了要么能拆成若干步这种操作，要么肯定不优。
- $10101\cdots$ 这种整个串都操作不了，需要拆开。

那么问题就转化为通过上面三种配对把两端 $1$ 中间 $01$ 交替的串的 $1$ 配掉。方式：中间没有 $0$ 就 $11$，否则把中间的 $0$ 削成两个然后 $1001$。

由于是两两配对，每次双方都会失去一个 $1$，大部分情况都能把 $1$ 全部配掉或者只剩下一个。只有最大的那一坨的 $1$ 数量超过了其他的 $1$ 数量和才会出现配不掉的情况。

因此 $1$ 数量下限要么是全局 $1$ 数量对 $2$ 取模，要么就是最大的一坨减去其他所有坨的大小。

这样基本就做完了。

然后考虑 $0$ 的情况。首先夹在 $1$ 中间的 $0$ 可以直接算，然后就是左右两边的了。这样就是在 $1$ 最少的情况下尽量保住左右两端的 $1$，分讨一下即可。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;
#define fr for
// #define int long long

inline int read(){
    int x=0,f=0;char ch=getchar();
    while(ch<'0'||ch>'9'){
        f|=ch=='-';ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return f?-x:x;
}

const int N=2e6+7;

char s[N];

/*

发现只要考虑 00,11,1001

101010101....是删不掉的

然后呢

一坨1可以删成 /2 个0 +（可能 1 个 1） 

一坨0可以删成 2 个0

怎么削 10101....?

只有相邻的 这样的连续段可能被削掉

 然后就是配对两个1，所以这部分1的贡献就是 max 段1 - 其他 段 1


考虑哪些0删不掉 

看左右即可 

然后判断一遍全0 

然后剩下的1中间0也删不掉 

但是边界的0怎么办？

那就是如果两边都是0，直接返回

如果有 1，那么如果那一块是唯一的最大的那一坨且配不掉，不能让这边变成0

 
 
  
*/

int lens[N],start[N];

void solve(){
  scanf("%s",s+1);
  int tot=0,n=strlen(s+1);
  s[n+1]=s[n+2]='?';
  int fl=1;
  fr(int i=1;i<=n;){
    fl&=s[i]=='0';
    if(s[i]=='1'){
      int j=i;
      while(j<=n&&s[j+1]=='0'&&s[j+2]=='1')j+=2;
      lens[++tot]=(j-i+2)/2;//这里lens是1的数量 
      i=j+1;
    }
    else i++;
  }
   if(n==1||!tot){
     puts("1");
     return;
   }
  int sum=accumulate(lens+1,lens+1+tot,0),mx=*max_element(lens+1,lens+1+tot);
  int cnt1=max((sum&1),mx-(sum-mx)); 
//  cerr<<"xyz "<<tot<<'\n';
//  cerr<<"zrr "<<cnt1<<'\n';
  if(cnt1==0)return void(puts("1"));
  int zrr;
  if(cnt1==1){
    int lim=(sum-1)/2;
    zrr=2-((s[1]=='1'&&(mx<=lim||lens[1]==mx))||(s[n]=='1'&&(mx<=lim||lens[tot]==mx)));
  }
  else{
    zrr=2-((s[1]=='1'&&(lens[1]==mx))+(s[n]=='1'&&(lens[tot]==mx)));

  }printf("%d\n",2*cnt1-1+zrr);
//  else printf("%d\n",cnt1+(s[1]=='0')+(s[n]=='0')+max(0,cnt1-1));
}
signed main(){
  int T=read();
  while(T--)solve();
}

/*
g++ -std=c++14 -O2 -Wall -Wshadow -Wextra -g 5.cpp -o 5
ulimit -s 512000
./5
*/

```

:::
