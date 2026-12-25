此题的思路从其他大佬的题解可以很清晰的看出来，能宅的天数与点外卖的次数成
单峰函数，所以我们**以点外卖的次数**为变量进行三分。

我一开始的代码如下

```cpp
	while(r-l>1){  //以外卖次数进行三分 
		mid = l+(r-l)/2;
		midl = mid-1;
		midr = mid+1;
		if(get_ans(midl)>get_ans(midr)) r = mid;
		else l = mid;
	}
	cout<<max(get_ans(l),get_ans(r));
```
然而这份代码只得了 90 分，样例七没有通过.

原因在于三分是无法判断数值相同的情况，如果在**峰值的左侧（或者右侧）出现了两个相等的值**，此时，我们将没有办法判断我们的 $l$ 与 $r$ 究竟该偏向哪边

我们可以通过递归来避免这样的问题

```cpp
//get_ans(x)是算出点x次外卖能宅几天
ll three_find(ll l,ll r){  //三分查找 
	ll midl,midr,save1,save2;
	bool q=false;  //表示是否出现了值相等无法判断的情况 
	while(r-l>1){  //以外卖次数进行三分
		midl = (l+r)/2-1;
		midr = (l+r)/2+1;
		save1 = get_ans(midl);
		save2 = get_ans(midr);
		if(save1 > save2) r = (l+r)/2;
		else if(save1 == save2){ //当出现相同值时，退出循环
			q = true;
			break;
		}
		else l = (l+r)/2;
	}
	ll ans = 0;
	if(q) {
		ll ans1 = get_ans(midl+1);
		if(ans1 != save1){ 
			ans = ans1; //如果两数之间的中间值不同，那么峰值一定在中间
		}
		else{  //峰值在哪边，哪边的最大值将!=get_ans(midl)
			ll ans2 = three_find(l,midl);
			if(ans2 != save1) ans = ans2;
			else{
				ll ans3 = three_find(midr,r);
				ans = ans>ans3 ? ans:ans3;
			}
		}
	}
	else ans = max(get_ans(l),get_ans(r));
	return ans;
}
```
由于是单峰函数，所以峰值只会出现在左侧、右侧 或者 中间，我们**只需求出其中一侧的最大值不等于原来的 $get\_ans(midl)$ 的值**，这样就不用再去求其它侧了

完整代码如下：
```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#define ll uint64_t
using namespace std;
ll m,f;
int n;
vector< pair<ll,ll> > v;
bool cmp(pair<ll,ll>& s1,pair<ll,ll>& s2){
	if(s1.first==s2.first) return s1.second>s2.second;
	return s1<s2;
}
void input(){  //读入数据
	cin>>m>>f;
	cin>>n;
	for(int i=0;i<n;i++) {
		pair<ll,ll> tem;
		cin>>tem.first>>tem.second;
		v.push_back(tem);
	}
}
void sort_v(){  //将食物按价格排序，删去价格高但保质期低的食物，修改 n=v.size() 
	sort(v.begin(),v.end(),cmp);
	auto pre = v.begin();
	for(auto it = v.begin()+1;it!=v.end();it++){
		if((*it).second<=(*pre).second) {
			v.erase(it);
			it = pre;
		}
		pre = it;
	}
	n = v.size();
}

ll get_ans(ll x){  //表示买x次外卖能活几天 
	if(x==0) return 0;
	ll w = m-x*f;
	ll ans = 0;
	for(int i=0;i<n;i++){ //表示买到了第几种食物 
		ll num = w/v[i].first; //这种食物最多能买多少个 
		if(num==0) break;  //一个都买不了，不买了 
		ll max_num = 0;  //表示这种食物最多能买几个不过期的 
		if(i==0){
			if(v[i].second+1>num/x) {  //为了防止数据超过long long 
				max_num = num+1;
			}
			else max_num = (v[i].second+1)*x;
		}
		else{
			if(v[i].second-v[i-1].second>num/x) {
				max_num = num+1;
			}
			else max_num = (v[i].second-v[i-1].second)*x;
		}
		if(num>max_num) num = max_num;//如果买的食物超过了保质期,就只买保质期内的食物 
		ans += num;
		w -= num*v[i].first;
	}
	return ans;
}

ll three_find(ll l,ll r){  //三分查找 
	ll midl,midr,save1,save2;
	bool q=false;  //表示是否出现了值相等无法判断的情况 
	while(r-l>1){  //以外卖次数进行三分
		midl = (l+r)/2-1;
		midr = (l+r)/2+1;
		save1 = get_ans(midl);
		save2 = get_ans(midr);
		if(save1 > save2) r = (l+r)/2;
		else if(save1 == save2){
			q = true;
			break;
		}
		else l = (l+r)/2;
	}
	ll ans = 0;
	if(q) {
		ll ans1 = get_ans(midl+1);
		if(ans1 != save1) ans = ans1;
		else{
			ll ans2 = three_find(l,midl);
			if(ans2 != save1) ans = ans2;
			else{
				ll ans3 = three_find(midr,r);
				ans = ans>ans3 ? ans:ans3;
			}
		}
	}
	else ans = max(get_ans(l),get_ans(r));
	return ans;
}

int main(){
	input();
	sort_v();
	//此题是单峰函数，使用三分来求解最大值
	cout<<three_find(0,m/(f+v[0].first));
	return 0;
}
```
