## 1. Description

给定一个 $1\sim n$ 的排列 $p$，请从这里面取出尽可能多的不交的上升子序列，且他们的长度为原排列的 LIS 的长度，并构造一组方案。

## 2. Solution

首先使用 $O(n\log n)$ 的算法求出 $f_i$ 表示以 $i$ 结尾的 LIS 的长度与原排列的 LIS 的长度，这一块比较基础，按下不表。

然后考虑构造方案，这里比较玄学，也比较难想到，考虑将 $(i,p_i)$ 视为一个点，反映到一个平面直角坐标系中，例如样例 $3$ 对应的排列可以视为下图。

![捕获](https://s1.imagehub.cc/images/2025/07/11/dd40466c4f084245b5df9426256d15dd.png)

根据 LIS 中相邻两项的定义 $i< j$ 且 $h_i<h_j$，可以发现一条完整的 LIS 反映到图中会是一条斜向右上的曲线，那么现在这个问题就被转换为了在图中构造尽可能多的合法曲线，他们之间没有公共的关键点。

更进一步的，我们发现 $f_i$ 相等的位置绝对不可能出现在同一条曲线上，因此将所有点按照 $f_i$ 分层，那么样例 $3$ 分层之后就可以得到这张图：

![捕获](https://s1.imagehub.cc/images/2025/07/11/a2827b3eb5585764e5e986858c35b211.png)

那么问题又转换为了在每层中选择一个点，不能重复选择，构成尽可能多的合法曲线。

我们发现，在同一组中，随着下标变大，对应的值越来越小，这样有一个很好看出的贪心，也就是每一次取出第一层中下标最小的点 $(x,p_x)$，然后遍历所有层，删除所有下标小于 $x$ 的位置，最后在每一层选择剩下的点中下标最小的那一个，检查是否合法即可。

具体的，我们判断假定上一个选择的点为 $(a,p_a)$，在这一层中剩下的点中饭下标最小的那一个为 $(b,p_b)$，如果 $p_a>p_b$，那么弹出 $(a,p_a)$，返回上一层重新选择。

这个贪心显然是正确的，我们只需要考虑两层之间这样决策的正确性，然后即可推广到更多层的情况。

我们不妨假设在第一层中有两个点 $(x_1,p_{x_1}),(x_2,p_{x_2})$，满足 $x_1<x_2,p_{x_1}>p_{x_2}$，如果可以接到这两个点之后的点组成的集合并不相同，那么贪心显然正确；而如果集合相同，对于第二层中下标最小且同时可以接到 $(x_1,p_{x_1}),(x_2,p_{x_2})$ 的点，我们把它分配给 $(x_1,p_{x_1})$，因为如果后面出现一个点又同时可以接到 $(x_1,p_{x_1}),(x_2,p_{x_2})$ 的点的话，我们可以把它分配给 $(x_2,p_{x_2})$；如果没有出现的话不管们将第一个点分配给哪一个点都只有一条曲线，不会减少。

所以贪心正确，因此，我们只需要记录每个层级的点，然后暴力模拟一下即可，每个点只会被尝试选中一次，时间复杂度就是 $O(n)$，那么最后的总体时间复杂度为 $O(n\log n)$。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=1e6+5;
int n,len;
int a[N],f[N],dp[N],path[N],q[N],head[N],tail[N],cnt[N];
vector<int>now,ans;
signed main(){
	read(n);
	for(int i=1,p;i<=n;i++){
		read(a[i]);
		if(len==0||f[len]<a[i]){
			f[++len]=a[i],dp[i]=len,cnt[len]++;
			continue;
		}
		p=lower_bound(f+1,f+len+1,a[i])-f;
		f[p]=a[i],dp[i]=p,cnt[p]++;
	}
	for(int i=1;i<=len;i++){
		cnt[i]+=cnt[i-1];
		head[i]=cnt[i-1]+1;
		tail[i]=cnt[i-1];
	}
	for(int i=1;i<=n;i++)
		q[++tail[dp[i]]]=i;
	while(1){
		if(now.empty()){
			if(tail[1]<head[1])break;
			now.push_back(q[head[1]]),head[1]++;
		}else if(now.size()<len){
			int x=now.size()+1;
			while(head[x]<=tail[x]&&q[head[x]]<now.back())head[x]++;
			if(tail[x]<head[x])break;
			if(a[q[head[x]]]<a[now.back()]){
				now.pop_back();
				continue;
			}
			path[now.back()]=q[head[x]];
			now.push_back(q[head[x]]),head[x]++;
		}else{
			ans.push_back(now.front());
			now.clear();
		}
	}
	write(ans.size()),Spa,write(len),Nxt;
	for(int x:ans){
		while(x){
			write(x),Spa;
			x=path[x];
		}
		Nxt;
	}
}
}
```
