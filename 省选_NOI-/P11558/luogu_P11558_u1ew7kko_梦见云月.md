🐏

不好说是不是题。

考虑手动模拟一下，因为我们发现知道前两项就可以推导出后续所有了：

$x,y,(y-x),(-x),(-y),(x-y),x,y,\dots$

我们发现这是以 $6$ 个为一组的循环。

因此考虑按照下标对 $6$ 取模分组，为 $A_{0\sim 5}$。

单独取出一个 $A$，考虑这一位分配的是 $w$，那么单独的贡献是 $\sum |A_i-w|$，总贡献就是六个相加。

这么考虑，绝对值函数本身是凸的；固定 $x$，关于 $y$ 是凸的；固定 $y$，关于 $x$ 是凸的。

因此我们对 $x,y$ 嵌套三分即可，时间复杂度 $O(n\log^2 V)$。

进一步把内部三分改为二分，看上去会劣，但是常数更小，因此更快。

为啥能改二分，因为我们发现对于 $\sum |A_i-w|$ 这个式子，取中位数是最优的，每个式子固定 $x$ 可以进行若干改写。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int sum[6][50005];
inline int get(int x,vector<int>vec,int opt){
	int len=vec.size();
	if(!len){
		return 0;
	}
	int p=upper_bound(vec.begin(),vec.end(),x)-vec.begin(); 
	return ((p-1>=0)?p*x-sum[opt][p-1]:0)+((p<len?(sum[opt][len-1]-(p-1>=0?sum[opt][p-1]:0)):0)-(len-p)*x); 
}
int n;
vector<int>vec[6];

int t[6];
int ans;

inline int ask(int x,int y){
	int res=0;
	t[0]=x;
	t[1]=y;
	for (int i=2;i<6;i++){
		t[i]=t[i-1]-t[i-2];
	}
	for (int i=0;i<6;i++){
		res+=get(t[i],vec[i],i);
	}
	return res;
}

inline int calc(int x){
	int m=vec[1].size()+vec[2].size()+vec[4].size()+vec[5].size();
    if(m==0){
    	return ask(x,0);
	}
    int k=(m-1)/2;
    int l=-2e9;
	int r=2e9;

    while(l<r){
        int mid=l+(r-l)/2;
        int cnt=0;
        cnt+=upper_bound(vec[1].begin(),vec[1].end(),mid)-vec[1].begin();
        cnt+=upper_bound(vec[2].begin(),vec[2].end(),mid-x)-vec[2].begin();
        cnt+=vec[4].size()-(lower_bound(vec[4].begin(),vec[4].end(),-mid)-vec[4].begin());
        cnt+=vec[5].size()-(lower_bound(vec[5].begin(),vec[5].end(),x-mid)-vec[5].begin());

        if(cnt>=k+1){
        	r=mid;
		}
        else{
        	l=mid+1;
		}
    }
    return ask(x,l);
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for (int i=0;i<n;i++){
		int x;
		cin>>x;
		ans+=x;
		vec[i%6].push_back(x);
	}
	for (int i=0;i<6;i++){
		sort(vec[i].begin(),vec[i].end());
		for (int j=0;j<vec[i].size();j++){
			if (j==0){
				sum[i][j]=vec[i][j];
			}
			else{
				sum[i][j]=sum[i][j-1]+vec[i][j];
			}
		}
	}
	
	int L=-2e9;
    int R=2e9;

    while (R-L>5){
        int m1=L+(R-L)/3;
        int m2=R-(R-L)/3;

        if (calc(m1)<=calc(m2)){
            R=m2-1;
        }
		else{
            L=m1+1;
        }
    }

    int ans=1e18;
    for (int x=L;x<=R;x++){
        ans=min(ans,calc(x));
    }
	cout<<ans;
	return 0;
}
```
