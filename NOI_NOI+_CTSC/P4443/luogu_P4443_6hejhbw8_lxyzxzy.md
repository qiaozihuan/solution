### P4443 [COCI2017-2018#3] Dojave 题解
前言：

这道题有常数较小的 $O(n)$ 非随机化解法。

解法说明：

第一部分思路其他题解已经讲的很好了，这里不再赘述。第二部分其他题解有随机化异或哈希，也有线段树，这里我只使用了单调栈。设 $id[i]$ 记录数字 $i$ 在排列中的位置, $L[i]$ 和 $R[i]$ 记录排列第 $i$ 位数字左右的匹配位置(两个数字匹配当且仅当两个数字异或和为 $2^m-1$ )，那么考虑维护不合法连续子序列区间右端点右移时的左端点，显然只需要维护最右的左端点，不难想到单调栈，随着右端点右移，数字匹配点在右端点左边的左端点会增加一个（就是该右端点的匹配点），并且新增一个左端点的不合法区间（也就是落在该区间的左端点需要删除），这些删除区间的右端点是递增的，一定是从右往左发挥作用，同样可以用另一个单调栈来维护。没看懂的话结合代码跑一下。至于复杂度，显然整体而言，左端点最多进栈一次，出栈一次。

```cpp
int main(){
	int m,n,a;
	scanf("%d",&m);
	if(m == 1){
		puts("2");
		return 0;
	}
	n = 1 << m;
	for(int i = 1;i <= n;i ++){
		a = read();
		id[a] = i;
		int b = id[a ^ (n-1)];
		if(b && b < i){
			R[b] = i;
			L[i] = b;
		}
	}
	int del = n;
	int top = 0;
	int top1 = 0;
	for(int i = 1;i <= n;i ++){
		if(L[i] == 0) st[++top] = i,vis[i] = 0;
		else{
			vis[L[i]] = 1;
			st1[++top1] = i;
			while(top1){
				int r = st1[top1];
				while(vis[st[top]] && st[top] > L[r] && st[top] < r) top --;
				if(st[top] <= L[r]) top1 --;
				else break;
			}
			if((top1 == 0 || st[top] > st1[top1]) && vis[st[top]]) last[i] = st[top] - 1;
			else last[i] = -1;
		}
	}
	long long sum = 0;
	for(int i = 1;i <= n;i ++){
		if(L[i] == 0 || last[i] == -1) continue;
		int x = (i - last[i]) / 2;
		x %= 2;
		ans[i][0] = (x == 0 ? 1:0) + ans[last[i]][x];
		ans[i][1] = (x == 1 ? 1:0) + ans[last[i]][1 ^ x];
		sum += ans[i][0];
	}
	cout<<1ll*n*(n+1)/2-sum<<endl;
	return 0;
}
```
