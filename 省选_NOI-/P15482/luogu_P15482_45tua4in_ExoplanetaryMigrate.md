考虑钦定某个颜色 $c$ 不选，那么这个颜色每次出现的位置将序列切成了若干段，最优的当然是每段全选。

按高度从低往高处理这样就只有加颜色。加颜色的影响：

- 加入其他颜色，增加某个区间的贡献。
- 在某个区间内加入 $c$，使这个区间被劈成两半，原来的区间消失。

因此每个区间从出现到删除贡献不减，只需要在即将被劈成两半之前查询一次算贡献即可，这时候这个区间贡献是最大的。

使用 `set` 维护当前每个颜色出现的位置即可快速找到劈开的区间，使用树状数组与扫描线即可快速算贡献。需要离散化。时间复杂度单老哥。

需要注意一些实现细节。

:::info[代码]
```cpp
#include<bits/stdc++.h>

#define int long long
#define fr for

using namespace std;
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=200007,md=1e9+7;
struct node{
  int x,y,c;
}a[N];
int d[N];

int bit[N];
set<int>s[N];
vector<int>ts[N];
void add(int x,int k){fr(;x<N;x+=x&-x)bit[x]+=k;}
int qry(int x){int res=0;fr(;x;x-=x&-x)res+=bit[x];return res;}
bool cmp(node _,node __){
  return _.y<__.y;
}

signed main(){
//  freopen("jewels.in","r",stdin);
//  freopen("jewels.out","w",stdout);
  int T=read();
  while(T--){
    int n=read(),k=read();
    fr(int i=1;i<=n;i++){
      ts[i].clear();s[i].clear();
      a[i].x=read();a[i].y=read();a[i].c=read();
      d[i]=a[i].x;bit[i]=0;
    }
    sort(d+1,d+1+n);
    int e=unique(d+1,d+1+n)-d-1;
    fr(int i=1;i<=n;i++){
      a[i].x=lower_bound(d+1,d+1+e,a[i].x)-d;
    }
    fr(int i=1;i<=n;i++){
      d[i]=a[i].y;
    }
    sort(d+1,d+1+n);
    int ee=unique(d+1,d+1+n)-d-1;
    fr(int i=1;i<=n;i++){
      a[i].y=lower_bound(d+1,d+1+ee,a[i].y)-d;ts[a[i].y].push_back(i);
    }
//    sort(a+1,a+1+n,cmp);
    int ans=0;
    fr(int i=1;i<=k;i++){
      s[i].insert(0);s[i].insert(e+1);
    }
    fr(int i=1;i<=ee;i++){
      fr(auto u:ts[i]){
        int x=a[u].x,c=a[u].c;
        auto it=s[c].lower_bound(x);
        if(*it==x)continue;
        int r=*it;int l=*--it;
        ans=max(ans,qry(r-1)-qry(l));
      }
      fr(auto u:ts[i]){
        add(a[u].x,1);
        s[a[u].c].insert(a[u].x);
      }
      
    }
    
    fr(int i=1;i<=k;i++){
      int las=-1;
      fr(auto u:s[i]){
        ans=max(ans,((las==-1)?-1:qry(u-1)-qry(las)));
        las=u;
      }
    }
    printf("%lld\n",ans);
  }
	return 0;
}

```

:::info
