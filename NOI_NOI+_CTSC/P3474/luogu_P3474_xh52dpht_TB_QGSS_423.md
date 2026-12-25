前置知识：单调栈，悬线法，二维前缀和。

读完题后，你发现价格要在区间 $[k,2k]$ 这个条件很麻烦，所以我们不妨对每个单位正方形的价格进行讨论，设价格为 $v$，一共有三种情况：

- $v<k$，这种情况下，单个无法满足题目要求，但他可以和别的正方形一起组成更大的矩形，就有可能达到要求。
- $k \le v \le 2k$，这种正方形已经满足要求，直接输出就好。
- $2k<v$，这种正方形无论怎么搭配都会超过区间，索性标记一下，之后不要选。

对所有正方形讨论后，最终剩下来的就只有第一种，我们利用悬线法求出整个矩阵的**极大权值和子矩阵**，只要权值和不小于 $k$，最终肯定有一种答案在这个子矩阵中诞生。怎么找呢？我们可以考察他的每一行：

- 如果它的权值在 $[k,2k]$ 之间，直接选取即可。
- 如果它的权值 $>2k$，从左往右依次删掉这一行的格子，因为格子的权值 $<k$，所以必然存在一个时刻它的权值位于 $[k,2k]$ 之间。
- 如果它的权值 $<k$，直接减去这一行，往下移一行重复操作。

最终肯定会得到一个答案，无解特判一下就行了，注意输出的 $x$，$y$ 是反的。

::::info[不好看的代码]
```cpp
#include<bits/stdc++.h>
#define lx x<<1
#define rx x<<1|1
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
using namespace std;
const int N=2e3+5;
ll n,K;
ll a[N][N],up[N][N],l[N],r[N];
ll qzh[N][N],ax,ay,x2,y2,sum;
ll calc(int x,int y,int l,int r){
    return qzh[l][r]-qzh[x-1][r]-qzh[l][y-1]+qzh[x-1][y-1];
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    cin>>K>>n;
    K*=2;
    for(int j=1; j<=n; j++){
        for(int k=1; k<=n; k++){
            cin>>a[j][k];
			qzh[j][k]=a[j][k]+qzh[j-1][k]+qzh[j][k-1]-qzh[j-1][k-1];
            if(a[j][k]>K) a[j][k]=0;
            if(a[j][k]>=K/2 && a[j][k]<=K) {cout<<k<<' '<<j<<' '<<k<<' '<<j;return 0;}
            if(a[j][k] && a[j-1][k]) up[j][k]+=up[j-1][k];
            if(a[j][k]) up[j][k]++;
        }
    }
    for(int j=1; j<=n; j++){
        vector<pll> q;
        memset(l,0,sizeof(l));
        memset(r,0,sizeof(r));
        for(int k=1; k<=n; k++){
            while(q.size() && q.back().second>=up[j][k]){
                q.pop_back();
            }
            l[k]=q.size()?q.back().first+1:1;
            q.push_back({k,up[j][k]});
        }
        while(q.size()) q.pop_back();
        for(int k=n; k>=1; k--){
            while(q.size() && q.back().second>=up[j][k]){
                q.pop_back();
            }
            r[k]=(q.size()?q.back().first-1:n);
            q.push_back({k,up[j][k]});
        }
        for(int k=1; k<=n; k++){
			if(!up[j][k]) continue;
            ll lsum=calc(j-up[j][k]+1,l[k],j,r[k]);
            if(lsum>sum){
                sum=lsum;
                ax=j-up[j][k]+1,ay=l[k],x2=j,y2=r[k];
            }
        }
    }
    if(sum<K/2) {cout<<"NIE";return 0;}
    for(int j=ax; j<=x2; j++){
		if(sum>=K/2 && sum<=K){
			cout<<ay<<' '<<j<<' '<<y2<<' '<<x2;
			return 0;
		}
        ll ysum=calc(j,ay,j,y2);
		if(ysum>=K/2 && ysum<=K) {
			cout<<ay<<' '<<j<<' '<<y2<<' '<<j;
			return 0;
		}
		if(ysum>K){
			for(int k=ay; k<=y2; k++){
           	 	if(ysum<=K && ysum>=K/2){
                	cout<<k<<' '<<j<<' '<<y2<<' '<<j;
                	return 0;
            	}
            	ysum-=a[j][k];
        	}
		}else{
			sum-=ysum;
		}
        
    }

    return 0;
}
```

::::
