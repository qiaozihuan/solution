咦想尽办法卡次数就做出来的交互，这凭啥紫？

首先特判 $h=2$，花 $3$ 次寻找根，对根询问 $1$ 次相邻加上对其中一个叶子询问 $1$ 次，能在 $5$ 次内解决。

首先考虑不考虑 $g(x)$ 限制怎么做。显然我们考虑利用 是否存在距此 $h$ 的点确认根节点，对根节点做 $h-1$ 次深度的询问，但无法得知根节点自身的值。这咋办？通过对根节点相邻的两点询问与其距离为 $1$ 的，再减去距根节点为 $2$ 的点重复算的贡献即可。这里我们选择先确认根节点及其相邻两点 $n$ 次，再从这 $3$ 个点中询问 $2$ 次获得根，对根询问 $h-1$ 次，对与根相邻的点各询问 $1$ 次相邻，即可 $n+h+3$ 次得到答案。

接下来考虑单点询问次数限制。区别于上面的对根询问，我们遍历整棵树对每个点询问相邻。我们发现，除根节点和叶子以外所有点都恰遍历了 $3$ 次，故单独搞出根和叶子权值即可。根节点仍按上面的方法通过对相邻查询减重复求得，而叶子结点我们可以在上面确认根时顺便求得，即距离与根相邻的点 $h$ 的点恰能覆盖另半边树，俩加起来正好能搞定所有的叶子结点权值。此时询问数是 $n+3+1+n$ 的，第一轮询问时少询问一个仍可确认根及相邻 $3$ 点，此时恰能 $2n+3$ 次获得满分，询问最多的点是根，共询问 $4$ 次（确认 $2$ 次，查距离为 $2$ 的权值和 $1$ 次，查相邻 $1$ 次）。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
long long ask(int u,int d);
long long solve(int subtask,int h)
{int n=(1<<h)-1;
 if(h==2) //特判掉
 {int id,id2=2;
  for(int i=1;i<=3;i++)
  {long long num=ask(i,2);
   if(num==0) id=i;
   else id2=i;
  }
  long long s1=ask(id,1),s2=ask(id2,1);
  return s1+s2;
 }
 int id,id2=0,id3=0,id4=0;
 for(int i=1;i<n;i++)
 {long long num=ask(i,h+1);
  if(num==0&&id2==0) id2=i;
  else if(num==0&&id3==0) id3=i;
  else if(num==0) id4=i;
 }
 if(id4==0) id4=n;
 long long num1=ask(id2,h),num2=ask(id3,h),num3=ask(id4,h);
 if(num1)
 {if(num2) id=id4;
  else {id=id3;id3=id4;}
 }
 else {id=id2;id2=id3;id3=id4;}
 long long s=2*(num1+num2+num3);//ask(id,h-1);s=s*2;
 num1=ask(id2,1),num2=ask(id3,1),num3=ask(id,2);
 s+=(num1+num2-num3)/2;
 for(int i=1;i<=n;i++)
 {if(i==id2) s+=num1;
  else if(i==id3) s+=num2;
  else s+=ask(i,1);
 }
 return s/3;
}
```
