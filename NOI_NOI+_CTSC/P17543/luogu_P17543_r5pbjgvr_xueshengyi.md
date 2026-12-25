### [P17543 [JAG 2026 Summer Camp #2] Deque Bracket Optimization](https://www.luogu.com.cn/problem/P17543)

> 给定长度为 $2n$ 的序列 $W$，求所有合法括号序列中，左括号位置对应权值和的最大值。

根据括号匹配，第一个位置必须是 `(`，最后一个位置必须是 `)`。内部位置（第 $2$ 到 $n−1$ 位）中，恰好选 $n−1$ 个作为 `(`。在第 $2$ 位到 第 $2i+1$ 个位置，至少要有 $i$ 个括号。

假设我们在中间每次看两个位置。每次往大根堆里放两个权值，弹出一个最大的，这个位置就是 `(`。

这是静态的做法，但是动态时间复杂度就会变成 $O(Q^2\log Q)$。

考虑优化。

不难发现我们要维护增量。

首先 $1$ 和 $3$ 随便维护。

难点在 $2$。

我们可以维护两个状态 $F,G$，分别表示从第一个元素开始维护和第二个元素开始维护。

做完了。

:::success[code]
```cpp
int t,x,y;
struct no{
	priority_queue<PII> out;
	priority_queue<PII,vector<PII>,greater<PII>> in;
	PII hd,tl;
	bool t=1;
	ll ans=0;
	void push_front(PII a,PII b){
		if(t) {hd=a,tl=b,t=0,ans=a.fi;return;}
		in.push(b);
		in.push(hd);
		PII u=in.top();in.pop();out.push(u);
		ans+=a.fi+b.fi-u.fi;
		hd=a;
	}
	void push_back(PII a,PII b){
		if(t) {return push_front(a,b);}
		out.push(tl);
		out.push(a);
		PII u=out.top();out.pop();in.push(u);
		ans+=u.fi;
		tl=b;
	}
}F,G;
void MAIN(){
	F=no(),G=no();
	int q;cin>>q;
	int id=0;
	while(q--){
		cin>>t>>x>>y;
		int idx=++id,idy=++id;
		if(t==1){
			if(F.t){
                F.push_front({y,idy},{x,idx});
            } 
			else{
				G.push_front({x,idx},F.hd);
				F.push_front({y,idy},{x,idx});
			}
		}
		if(t==2){
			if(F.t){
				G=no();
				F.push_front({x,idx},{y,idy});
			}
			else{
				swap(F,G);
				F.push_front({x,idx},G.hd);
                F.push_back(G.tl,{y,idy});
			}
		}
		if(t==3){
			if(F.t){
                F.push_back({x,idx},{y,idy});
            } 
			else{
				G.push_back(F.tl,{x,idx});
				F.push_back({x,idx},{y,idy});
			}
		}
		cout<<F.ans<<endl;
	}
}
```
:::
