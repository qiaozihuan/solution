分享一种纯分块做法。

由于我不想写 cdq 分治和树套树这些东西，所以我用分块和操作分块过了这道题。

把所在行看成 $x$ 坐标，数值看成 $y$ 坐标，那么这题转化为求到某个点的曼哈顿距离不超过 $k$ 的点数。

首先套路地把曼哈顿距离转成切比雪夫距离，具体地，令 $(x,y) \to (x+y,x-y)$。这样就转化为求四个角分别为 $(x+k,y+k),(x-k,y+k),(x+k,y-k),(x-k,y-k)$ 的矩形中点的数量。

考虑不带修改怎么做。这里简单介绍分块做法：外层按 $x$ 排序，按块长为 $B_1$ 分块；每一块内再按 $y$ 排序。查询的话，散块直接暴力，整块的话由于已经保证 $x$ 在范围内，直接二分找合法 $y$ 的左边界和右边界即可。

以下认为 $n$ 与修改次数、查询次数大概同阶。

取 $B_1=\sqrt {n \log n}$，每次查询 $O(\sqrt {n \log n})$。

接下来考虑带上修改（加点）怎么做。有个很暴力的方法是操作分块，其实很简单，就是把加的点先存起来，查询暴力遍历暂存的点，每 $B_2$ 次操作暴力重构并清空暂存的数组。

取 $B_2=\sqrt{n \log n}$。总复杂度 $O(n \sqrt{n \log n})$，可以通过。实际最优块长由具体实现决定。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define fr for
//#define int long long

using namespace std;

inline int read(){
  int x=0,f=0;char ch=getchar();
  while(ch<'0'||ch>'9'){f|=ch=='-';ch=getchar();}
  while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
  return f?-x:x;
}
const int N=2e5+7,B=2000,B2=7000;

struct pt{
  int x,y;
}a[N];
int pcnt=0,num;
int bl[N/B+7][B+7];
int L[N],R[N],cnt[N];
vector<pt>bf;

#define x1 f572ewqdxf7239tedfyt3wef6t7923fd23f9df79d23edf73223dyfd32
#define x2 e32e8g0d2df8g0634fg0gy8f34d3f80f430hf3479f349g73f479f9430f3470gf34
#define y1 f34b87fv374t9c3get97cg734fd8gh934fvg34_f34f7y34fy743f743f43f4g45t54g435g543g
#define y2 ddbwiedu32d23vcefvrwefvclwrlvbvVY32932dIEDd2c4cg7432vc9t24fv4v4bvTGFBEFCWEFVWEf32f324f2 
int n,q;
inline bool cmp(pt _,pt __){
  return _.x<__.x;
}


inline void rebuild(){
  fr(auto p:bf)a[++pcnt]=p;
  bf.clear();
  sort(a+1,a+pcnt+1,cmp);
  num=(pcnt+B-1)/B;
  fr(int i=1;i<=num;i++){
    L[i]=R[i-1]+1;R[i]=L[i]+B-1;cnt[i]=0;
  }R[num]=pcnt;
  fr(int i=1;i<=num;i++){
    fr(int j=L[i];j<=R[i];j++){
      bl[i][++cnt[i]]=a[j].y;
    }
    sort(bl[i]+1,bl[i]+cnt[i]+1);
  }
}

inline int qryv(int id,int y1,int y2){
  int l=lower_bound(bl[id]+1,bl[id]+1+cnt[id],y1)-bl[id],r=upper_bound(bl[id]+1,bl[id]+1+cnt[id],y2)-bl[id];
  return r-l;
}
inline int qryall(int x1,int y1,int x2,int y2){
  int ans=0;
  fr(int i=1;i<=num;i++){
    int l=a[L[i]].x,r=a[R[i]].x;
    if(x1<=l&&r<=x2){
      ans+=qryv(i,y1,y2);
      continue;
    }
    fr(int j=L[i];j<=R[i];j++){
      ans+=x1<=a[j].x&&a[j].x<=x2&&y1<=a[j].y&&a[j].y<=y2;
    }
  }
  return ans;
}

int val[N];

inline int qry(int x,int k){
  int xx=x+val[x],yy=x-val[x];
  int x1=xx-k,y1=yy-k,x2=xx+k,y2=yy+k;
  int ans=qryall(x1,y1,x2,y2);
  fr(auto p:bf){
    if(x1<=p.x&&p.x<=x2&&y1<=p.y&&p.y<=y2)ans++;
  }
  return ans;
}

inline void ins(int x,int v){
  bf.push_back((pt){x+v,x-v});
  if(bf.size()>=B2)rebuild();
}

char op[55];
signed main(){
  n=read(),q=read();
  fr(int i=1;i<=n;i++){
    val[i]=read();ins(i,val[i]);
  }
  rebuild();
  while(q--){
    scanf("%s",op+1);
    int x=read(),k=read();
    switch(op[1]){
      case 'M':{
        val[x]=k;ins(x,k);
        break;
      }
      case 'Q':{
        printf("%d\n",qry(x,k));
        break;
      }
    }
  }
  return 0;
}
```

:::
