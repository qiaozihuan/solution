借鉴了 EI 的题解。感觉另一篇不太诗人。

绿题我是无所谓的，但我的某一个模拟赛 T1 没切的朋友破防了，哈哈。

原题目可以用坐标系模型描述。一杯水表示为一个向量，横坐标对应体积，斜率对应温度。

注意到这时可以将倒水描述成向量加法。

显然考虑把前后向量按照斜率排序。

![](https://cdn.luogu.com.cn/upload/image_hosting/8deq4ql7.png)

这里首先热量相等，所以肯定首尾相接。

这时再看组合意义会发现向量加法在这里就是收缩凸包。

那么充要条件就是原凸包完全包含目标凸包。

由于端点个数少直接每一段判是否有交即可。

部分代码：

```cpp
int T,n;pair<int,long long>a[N],b[N];long long sum1,sum2;
struct line{int k;long long b,c;line(int a1=0,long long a2=0,long long a3=0){k=a1,b=a2,c=a3;}long long operator[](const long long x){return k*(x-c)+b;}};
signed main(){
	for(cin>>T;T--;){
		cin>>n,sum1=sum2=0;
		for(int i=1,x,y,z;i<=n;i++)cin>>x>>y>>z,a[i]=make_pair(y,x),b[i]=make_pair(z,x),sum1+=1ll*x*y,sum2+=1ll*x*z;
		if(sum1!=sum2)cout<<"NIE\n";
		else{
			sort(a+1,a+1+n),sort(b+1,b+1+n);
			for(int i=1;i<=n;i++)a[i].second+=a[i-1].second,b[i].second+=b[i-1].second;
			if(a[1].first>b[1].first||a[n].first<b[n].first)cout<<"NIE\n";
			else{
				bool flag=0;
				line A=line(a[1].first,0,0),B=line(b[1].first,0,0);
				for(int L=1,R=1;L<n||R<n;){
					long long x=min(a[L].second,b[R].second);
					if(A[x]>B[x]){flag=1,cout<<"NIE\n";break;}
					if(a[L].second==b[R].second)A=line(a[L+1].first,A[a[L].second],a[L].second),B=line(b[R+1].first,B[b[R].second],b[R].second),++L,++R;
					else if(a[L].second<b[R].second)A=line(a[L+1].first,A[a[L].second],a[L].second),++L;
					else B=line(b[R+1].first,B[b[R].second],b[R].second),++R;
				}
				if(!flag)cout<<"TAK\n";
			}
		}
	}
	return 0;
}
```
