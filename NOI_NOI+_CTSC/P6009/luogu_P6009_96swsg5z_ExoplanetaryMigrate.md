静态的区间询问考虑猫树分治。

值域特别小，为了方便合并信息，设 $f_{i,j}$ 为下标 $i$ 开始最后一个元素为 $j$ 的不下降子序列数，$g_{i,j}$ 为下标 $i$ 结尾第一个元素为 $j$ 的不下降子序列数。

跨中点的答案就是 $1+ \sum _i f_{l,i}+\sum _i g_{r,i}+ \sum _{i \leq j}f_{l,i}g_{r,j}$。

考虑怎么预处理。

那么如何预处理 $f$ 呢？定义辅助状态 $h_{i,j}$ 为第一个数是 $i$ 最后一个数是 $j$ 的不下降子序列个数。

转移就变成了：

$$

h_{i,j} \gets h_{i,j}+ \sum _{k \geq i}h_{k,j} \\

f_{pos,j} \gets \sum_i h_{i,j}

$$

同理可以这样预处理 $g$。

然后就很好预处理了。时间复杂度 $O(nk^2 \log n+qk^2)$，空间复杂度 $O(n+q+k^2)$。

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
const int N=50007,md=1000000007,M=200007,K=27;

int f[N][K],g[N][K],h[K][K],tmp[K];
int a[N];
int n,k,Q;
struct qs{
  int l,r,id;
};
int ans[M];
vector<qs>qz;
void solve(int l,int r,vector<qs>&q){
  if(q.empty())return;
  if(l==r){
    fr(auto u:q)ans[u.id]=2;
    return;
  }
  memset(h,0,sizeof h);
  int mid=l+r>>1;
  
  fr(int i=mid;i>=l;i--){
    memset(tmp,0,sizeof tmp);
    fr(int j=a[i];j<=k;j++){
      fr(int _k=a[i];_k<=j;_k++){
        (tmp[j]+=h[_k][j])%=md;
      }
    }
    (tmp[a[i]]+=1)%= md;
    
    fr(int j=a[i];j<=k;j++){
      (h[a[i]][j]+=tmp[j])%=md;
    }
    fr(int j=1;j<=k;j++){f[i][j]=0;
      fr(int _k=1;_k<=k;_k++){
        (f[i][j]+=h[_k][j])%=md;
      }
    }
  }
  memset(h,0,sizeof h);
  fr(int i=mid+1;i<=r;i++){
    memset(tmp,0,sizeof tmp);
    fr(int j=1;j<=a[i];j++){
      fr(int _k=j;_k<=a[i];_k++){
        (tmp[j]+=h[j][_k])%=md;
      }
    }
    (tmp[a[i]]+=1)%= md;
    
    fr(int j=1;j<=a[i];j++){
      (h[j][a[i]]+=tmp[j])%=md;
    }
    fr(int j=1;j<=k;j++){g[i][j]=0;
      fr(int _k=1;_k<=k;_k++){
        (g[i][j]+=h[j][_k])%=md;
      }
    }
  }
  vector<qs>ql,qr;
  fr(auto u:q){
    if(u.l<=mid&&mid<u.r){
      int nl=u.l,nr=u.r;
      int res=1;
      fr(int i=1;i<=k;i++){
        (res+=f[nl][i]+g[nr][i])%=md;
      }
      int suf=0;
      fr(int i=k;i;i--){
        (suf+=g[nr][i])%=md;
        (res+=f[nl][i]*suf)%=md;
      }
      ans[u.id]=res;
    }
    else if(u.l<=mid){
      ql.push_back(u);
    }
    else{
      qr.push_back(u);
    }
  }
  solve(l,mid,ql);
  solve(mid+1,r,qr);
}
signed main(){
  n=read(),k=read();
  fr(int i=1;i<=n;i++)a[i]=read();
  Q=read();
  fr(int i=1;i<=Q;i++){
    int l=read(),r=read();
    qz.push_back({l,r,i});
  }
  solve(1,n,qz);
  fr(int i=1;i<=Q;i++)printf("%lld\n",ans[i]);
	return 0;
}

```

:::
