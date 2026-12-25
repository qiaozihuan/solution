没有废话。
## Description
题目链接：[P4106](https://www.luogu.com.cn/problem/P4106)
## Solution
从很小的情况考虑，看题面上的样例。手算的做法应该是设原式为
$$
a_0 + a_1x_1 + a_2x_2 + a_3x_1x_2
$$
通过加减，把关于 $x_2$ 和 $x_1$ 的项逐渐消去，得到常数项后再回代，逐个得出答案。

然后我们发现加减的两个式子的位置也是有规律的，如果把 $-1$ 看作 $0$，把 $+1$ 看作 $1$，式子的系数从小到大排序：
 - 一式：$x_1 = - 1$，$x_2 = - 1$。
 - 二式：$x_1 = - 1$，$x_2 = + 1$。
 - 三式：$x_1 = + 1$，$x_2 = - 1$。
 - 四式：$x_1 = + 1$，$x_2 = + 1$。

一式二式相加得到 $x_1 = - 1$ 时无 $x_2$ 的值 $( + a_0)$；

三式四式相加得到 $x_1 = 1$ 时无 $x_2$ 的值 $( + a_0)$；

二式一式相减得到 $x_2 = 1$ 时无 $x_1$ 的值 $( -  a_3)$；

四式三式相减得到 $x_2 = 1$ 时无 $x_1$ 的值 $( + a_3)$；

两个相加的结果再相加得出 $a_0$，相减得出 $a_1$，两个相减的结果同理。

可以发现，这样做其实就是把问题的规模变成了一半，可以递归求解。但空间很小，为了不递归，可以仿照 FFT 等，通过位置安排来直接循环做。实际上，最初的相邻两位置加减，让 $x_n$ 的有无与该位置末位的 $0$ 或 $1$ 对应。以此类推，如果倍增加减，则每个 $x_i$ 的有无就和该位置的第 $i$ 位的 $0$ 或 $1$ 对应。所以最后答案的 $x_i$ 情况就和其位置上的 $0$ 或 $1$ 分布情况一样，像 FWT 一样跳着加减就能得到。

过程中不要除以 $2$，最后输出时把 $2^n$ 放在分母上。
## AC Code
```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
using namespace std;
typedef double db;
int const xn=(1<<20);
int n,lim,f[xn];
char dc[25];
int gcd(int a,int b){return b?gcd(b,a%b):a;}
void get()
{
  scanf("%s",dc); int t=0; db ff;
  for(int j=0;j<n;j++){t<<=1; if(dc[j]=='+')t|=1;}
  scanf("%lf",&ff); 
  if(ff>0)f[t]=(int)(ff*100+0.5);
  else f[t]=(int)(ff*100-0.5);//!
}
void print(int x,int s)
{
  if(x==0)return; if(x<0)putchar('-'),x=-x;//
  int t=(100<<n),g=gcd(x,t);//t:100*(/2)^n
  if(g==t)printf("%d",x/g); else printf("%d/%d",x/g,t/g);
  if(!s){puts(""); return;} putchar(' ');
  for(int i=n-1,nw=1;i>=0;i--,nw++)if(s&(1<<i))printf("x%d",nw);
  puts("");
}
void work(int nw,int s)
{
  int t=((s<<1|1)<<(n-nw));
  print(f[t],t); if(nw==n)return;
  work(nw+1,(s<<1)|1);
  work(nw+1,(s<<1));
}
int main()
{
  scanf("%d",&n); lim=(1<<n);
  for(int i=1;i<=lim;i++)get();
  for(int i=0;i<n;i++)
    {
      int t=(1<<i),d=(t<<1);
      for(int j=0;j<lim;j+=d)
    for(int k=0;k<t;k++)
      {
        int x=f[j+k],y=f[j+t+k];
        f[j+k]=x+y; f[j+t+k]=y-x;
      }
    }
  print(f[0],0); work(1,0);
  return 0;
}
```
完结撒花！
