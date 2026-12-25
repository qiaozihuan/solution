# [P7109](https://www.luogu.com.cn/problem/P7109)

思路：先考虑如果有一个无限容量的桶怎么做，可以从小到大求完每个桶后将桶内的水倒进那个无限容量的桶内，这样就可以用二分在 $2\times\log n$ 操作内完成求解，那考虑现在怎么做，不妨将最后一个桶当作垃圾桶，但我们要考虑他满了怎么板，可以依次顺位到下一个桶，这样每个桶的式子就是 $a_{n}=n+c-\sum_{i=j}^{k}a_{i}$，这里的 $a_{i}$ 并不是初始的 $a_{i}$，而是倒完上一个桶剩下的。注意一点细节，然后就做完了。

### code

```cpp
int n;
int ans[N];
inline bool pour(int x,int y){
	cout<<"? "<<x<<' '<<y<<endl;
	int temp;
	cin>>temp;
	return temp;
}
inline int calc(int x){
	int l=1,r=x;
	int res=0;
	while(l<=r){
		int mid=l+r>>1;
		if(pour(x,mid)){
			res=mid;
			l=mid+1;
		}else r=mid-1;
		pour(mid,x);
	}
	return res;
}
inline void solve(){
	read(n);
	int pos=n;
	for(int i=1;i<=pos;++i){
		int now=calc(i);
		ans[i]+=now;
		while(i<pos){
			if(!pour(i,pos)){
				ans[pos]-=now;
				break;
			}
			int temp=now;
            now=calc(i);
			ans[pos]+=pos+now-temp;
			--pos;
		}
	}
	cout<<"! ";
	for(int i=1;i<=n;++i){
		cout<<ans[i]<<' ';
	}
	
}
```
