题目链接：[P4911](https://www.luogu.com.cn/problem/P4911)

超级大模拟。思维不难，但很考验人的耐心。

## 零、变量的定义

``` cpp
// 寄存器
int r1, r2, r3, r4, e1, e2, e3, e4, flag, val, ret, line;

// 地址栈
stack<int> sAddr;

// 函数表，是「函数名 → 函数的起始行号」的映射
map<string, int> func;
```

## 一、善于使用 `enum` 和 `map`

`enum`（枚举）的学习资料：[菜鸟教程 c-enum](https://www.runoob.com/cprogramming/c-enum.html)

利用 `enum` 给每类汇编指令设置枚举值 `command_type`。

``` cpp
enum command_type {
	HLT,
	NOP,
	UDEF,
	SET,
	JMP,
	JIF,
	CALL,
	RET,

	...
};
```

通过 `map` 建立「`string` → `command_type`」和「`string` → 寄存器地址」的映射，便于后续的解析。

``` cpp
map<string, command_type> command_map {
	{ "hlt", 	HLT },
	{ "nop", 	NOP },
	{ "udef", 	UDEF },
	{ "set", 	SET },
	{ "jmp", 	JMP },
	{ "jif", 	JIF },
	{ "call", 	CALL },
	{ "ret", 	RET },

	...
};
```

``` cpp
map<string, int*> params_map {
	{ "r1", 	&r1 },
	{ "r2", 	&r2 },
	{ "r3", 	&r3 },
	{ "r4", 	&r4 },
	{ "e1", 	&e1 },
	{ "e2", 	&e2 },
	{ "e3", 	&e3 },
	{ "e4", 	&e4 },
	{ "flag", 	&flag },
	{ "val", 	&val },
	{ "ret", 	&ret },
	{ "line", 	&line }
};
```

## 二、单行指令的解析

首先实现 `get_arg` 和 `get_addr` 方法。

- `int get_arg(string)`：找到 `string` 所对应的寄存器的地址，返回该寄存器中存放的数字；若找不到则使用 `stoi` 函数将该字符串转为整数并返回。

- `int* get_addr(string)`：找到 `string` 所对应的寄存器的地址，返回此地址；若找不到则返回空指针。

``` cpp
int get_arg(string param) {
	auto m_param = param.substr(1);
	if (params_map.find(m_param) != params_map.end())
		return *params_map[m_param];
	// else
		return stoi(param);
}

int* get_addr(string param) {
	auto m_param = param.substr(1);
	if (params_map.find(m_param) != params_map.end())
		return params_map[m_param];
	// else
		return nullptr;
}
```

有了这两个函数，就可以：

``` cpp
get_arg("val"); 	// 得到寄存器 val 中的数字
get_arg("114514"); 	// 得到数字 114514
get_addr("ret");	// 得到寄存器 ret 的内存地址
```

接下来把单行命令封装成 `struct Ktx_data`。

- `Ktx_data& Ktx_data::init()`：从控制台读取一行命令，解析，并返回自身。
- `int Ktx_data::argAt(int i)`：返回第 `i` 个参数。
- `int* Ktx_data::addrAt(int i)`：返回第 `i` 个参数的内存地址
- `bool Ktx_data::hasArg(int i)`：判断第 `i` 个参数是否存在

``` cpp
struct Ktx_data {
	string cmd;
	vector<string> args;
	
	Ktx_data& init() {
		cin >> cmd;
		
		if (cmd.back() == ';') {
			cmd.pop_back();
			return *this;
		}
		
		string place_holder;
		while (cin >> place_holder) {
			args.push_back(place_holder);
			if (place_holder.back() == ';') {
				args.back().pop_back();
				break;
			}
		}
		
		return *this;
	}
	int argAt(int index) {
		return get_arg(args[index]);
	}
	int* addrAt(int index) {
		return get_addr(args[index]);
	}
	bool hasArg(int index) {
		return index < (int)args.size();
	}
};
```

## 三、汇编程序的运行

这里使用 `vector` 存储指令行。题目规定行号从 $1$ 开始计算，故先往 `vector` 中推入一个空的 `Ktx_data`，确保后续的下标是从 $1$ 开始延续的。

``` cpp
int main() {
	vector<Ktx_data> command_line;
	command_line.push_back(Ktx_data());

	...
}
```

读取并解析所有 $n$ 行指令。

``` cpp
int main() {
	...
    
	int n;
	scanf("%d", &n);

	for (int i = 1; i <= n; i ++) {
		command_line.push_back(Ktx_data().init());
	}

	...
}
```

处理所有函数名。

``` cpp
int main() {
	...

	for (int i = 1; i <= n; i ++) {
		const auto &_data = command_line[i];
		if (_data.cmd == "function") {
			func[_data.args[0]] = i + 1;
		}
	}

	...
}
```

严格按照文档的要求，执行所有 $n$ 行指令。

``` cpp
int main() {
	...

	for (int i = 1; i <= n; i++) {
		
		auto _data = command_line[i];
		int* target;
		int param;
		
		command_type command = command_map[_data.cmd];
		
		// 控制类指令
		switch(command) {
		case HLT:
			return 0;
		case NOP:
			break;
		case UDEF:
			break;
		case SET:
			*_data.addrAt(1) = _data.argAt(0);
			break;
		case JMP:
			i = _data.argAt(0) + line - 1;
			break;
		case JIF:
			if ((_data.hasArg(1) && _data.argAt(1)) || flag)
				i = _data.argAt(0) + line - 1;
			break;
		case CALL:
			sAddr.push(i + 1);
			i = _data.argAt(0) - 1;
			break;
		case RET:
			if (sAddr.size()) {
				auto top = sAddr.top();
				sAddr.pop();
				i = top - 1;
			}
			if (_data.hasArg(0))
				ret = _data.argAt(0);
			break;
		case CALLFUNC:
			sAddr.push(i + 1);
			i = func[_data.args[0]] - 1;
			line = i;
			break;
		default:
			break;
		}
		
		// 运算类指令
		target = _data.hasArg(1) ? _data.addrAt(1) : &val;
		switch(command) {
		case INV:
			*target = - _data.argAt(0);
			break;
		default:
			break;
		}
		
		target = _data.hasArg(2) ? _data.addrAt(2) : &val;
		switch(command) {
		case ADD:
			*target = _data.argAt(0) + _data.argAt(1); 	break;
		case SUB:
			*target = _data.argAt(0) - _data.argAt(1); 	break;
		case MULT:
			*target = _data.argAt(0) * _data.argAt(1); 	break;
		case IDIV:
			*target = _data.argAt(0) / _data.argAt(1); 	break;
		case MOD:
			*target = _data.argAt(0) % _data.argAt(1); 	break;
		case LSFT:
			*target = _data.argAt(0) << _data.argAt(1); break;
		case RSFT:
			*target = _data.argAt(0) >> _data.argAt(1); break;
		case BAND:
			*target = _data.argAt(0) & _data.argAt(1); 	break;
		case BOR:
			*target = _data.argAt(0) | _data.argAt(1); 	break;
		case BXOR:
			*target = _data.argAt(0) ^ _data.argAt(1); 	break;
		default:
			break;
		}
		
		// 逻辑类指令
		target = _data.hasArg(2) ? _data.addrAt(2) : &flag;
		switch(command) {
		case LGR:
			*target = _data.argAt(0) > _data.argAt(1); 	break;
		case LLS:
			*target = _data.argAt(0) < _data.argAt(1); 	break;
		case LGE:
			*target = _data.argAt(0) >= _data.argAt(1); break;
		case LLE:
			*target = _data.argAt(0) <= _data.argAt(1); break;
		case LEQL:
			*target = _data.argAt(0) == _data.argAt(1); break;
		case LAND:
			*target = _data.argAt(0) && _data.argAt(1); break;
		case LOR:
			*target = _data.argAt(0) || _data.argAt(1); break;
		default:
			break;
		}
		
		// 输入输出类指令
		target = _data.hasArg(0) ? _data.addrAt(0) : &flag;
		switch(command) {
		case RINT:
			scanf("%d", target);
			break;
		case RCH:
			*target = getchar();
			if (*target == '\r')
				*target = getchar();
			break;
		case WINT:
			param = _data.hasArg(0) ? _data.argAt(0) : val;
			if (_data.hasArg(0) && _data.addrAt(0) == &line)
				printf("%d", i);
			else
				printf("%d", param);
			break;
		case WCH:
			param = _data.hasArg(0) ? _data.argAt(0) : val;
			putchar(param);
			break;
		default:
			break;
		}
	}

	return 0;
}
```

## 代码

整个处理器被包装成 `class Ktx_Core`，部分地方和上述内容会有所区别。

``` cpp
#include <bits/stdc++.h>

using namespace std;

class Ktx_Core {
private:
	int r1, r2, r3, r4, e1, e2, e3, e4, flag, val, ret, line;
	stack<int> sAddr;
	map<string, int> func;

	enum command_type {
		HLT,
		NOP,
		UDEF,
		SET,
		JMP,
		JIF,
		CALL,
		RET,
		CALLFUNC,
		INV,
		ADD,
		SUB,
		MULT,
		IDIV,
		MOD,
		LSFT,
		RSFT,
		BAND,
		BOR,
		BXOR,
		LGR,
		LLS,
		LGE,
		LLE,
		LEQL,
		LAND,
		LOR,
		RINT,
		RCH,
		WINT,
		WCH
	};
	
	map<string, command_type> command_map {
		{ "hlt", 	HLT },
		{ "nop", 	NOP },
		{ "udef", 	UDEF },
		{ "set", 	SET },
		{ "jmp", 	JMP },
		{ "jif", 	JIF },
		{ "call", 	CALL },
		{ "ret", 	RET },
		{ "callfunc", CALLFUNC },
		{ "inv", 	INV },
		{ "add", 	ADD },
		{ "sub", 	SUB },
		{ "mult", 	MULT },
		{ "idiv", 	IDIV },
		{ "mod", 	MOD },
		{ "lsft", 	LSFT },
		{ "rsft", 	RSFT },
		{ "band", 	BAND },
		{ "bor", 	BOR },
		{ "bxor", 	BXOR },
		{ "lgr", 	LGR },
		{ "lls", 	LLS },
		{ "lge", 	LGE },
		{ "lle", 	LLE },
		{ "leql", 	LEQL },
		{ "land", 	LAND },
		{ "lor", 	LOR },
		{ "rint", 	RINT },
		{ "rch", 	RCH },
		{ "wint", 	WINT },
		{ "wch", 	WCH }
	};

	map<string, int*> params_map {
		{ "r1", 	&r1 },
		{ "r2", 	&r2 },
		{ "r3", 	&r3 },
		{ "r4", 	&r4 },
		{ "e1", 	&e1 },
		{ "e2", 	&e2 },
		{ "e3", 	&e3 },
		{ "e4", 	&e4 },
		{ "flag", 	&flag },
		{ "val", 	&val },
		{ "ret", 	&ret },
		{ "line", 	&line }
	};
	
	int get_arg(string param) {
		auto m_param = param.substr(1);
		if (params_map.find(m_param) != params_map.end())
			return *params_map[m_param];
		// else
			return stoi(param);
	}

	int* get_addr(string param) {
		auto m_param = param.substr(1);
		if (params_map.find(m_param) != params_map.end())
			return params_map[m_param];
		// else
			return nullptr;
	}
	
	struct Ktx_data {
		string cmd;
		vector<string> args;
		Ktx_Core* parent;
		
		Ktx_data(Ktx_Core* parent):
			parent(parent) {}
		
		Ktx_data& init() {
			cin >> cmd;
			
			if (cmd.back() == ';') {
				cmd.pop_back();
				return *this;
			}
			
			string place_holder;
			while (cin >> place_holder) {
				args.push_back(place_holder);
				if (place_holder.back() == ';') {
					args.back().pop_back();
					break;
				}
			}
			
			return *this;
		}
		int argAt(int index) {
			return parent->get_arg(args[index]);
		}
		int* addrAt(int index) {
			return parent->get_addr(args[index]);
		}
		bool hasArg(int index) {
			return index < (int)args.size();
		}
	};
	
	vector<Ktx_data> command_line;

public:
	int exec() {
		int n;
		scanf("%d", &n);
		
		command_line.push_back(Ktx_data(this));
		
		for (int i = 1; i <= n; i ++) {
			command_line.push_back(Ktx_data(this).init());
		}
		for (int i = 1; i <= n; i ++) {
			const auto &_data = command_line[i];
			if (_data.cmd == "function") {
				func[_data.args[0]] = i + 1;
			}
		}
		for (int i = 1; i <= n; i++) {
			
			auto _data = command_line[i];
			int* target;
			int param;
			
			command_type command = command_map[_data.cmd];
			
			// ctrl
			switch(command) {
			case HLT:
				return 0;
			case NOP:
				break;
			case UDEF:
				break;
			case SET:
				*_data.addrAt(1) = _data.argAt(0);
				break;
			case JMP:
				i = _data.argAt(0) + line - 1;
				break;
			case JIF:
				if ((_data.hasArg(1) && _data.argAt(1)) || flag)
					i = _data.argAt(0) + line - 1;
				break;
			case CALL:
				sAddr.push(i + 1);
				i = _data.argAt(0) - 1;
				break;
			case RET:
				if (sAddr.size()) {
					auto top = sAddr.top();
					sAddr.pop();
					i = top - 1;
				}
				if (_data.hasArg(0))
					ret = _data.argAt(0);
				break;
			case CALLFUNC:
				sAddr.push(i + 1);
				i = func[_data.args[0]] - 1;
				line = i;
				break;
			default:
				break;
			}
			
			// calc
			target = _data.hasArg(1) ? _data.addrAt(1) : &val;
			switch(command) {
			case INV:
				*target = - _data.argAt(0);
				break;
			default:
				break;
			}
			
			target = _data.hasArg(2) ? _data.addrAt(2) : &val;
			switch(command) {
			case ADD:
				*target = _data.argAt(0) + _data.argAt(1); 	break;
			case SUB:
				*target = _data.argAt(0) - _data.argAt(1); 	break;
			case MULT:
				*target = _data.argAt(0) * _data.argAt(1); 	break;
			case IDIV:
				*target = _data.argAt(0) / _data.argAt(1); 	break;
			case MOD:
				*target = _data.argAt(0) % _data.argAt(1); 	break;
			case LSFT:
				*target = _data.argAt(0) << _data.argAt(1); break;
			case RSFT:
				*target = _data.argAt(0) >> _data.argAt(1); break;
			case BAND:
				*target = _data.argAt(0) & _data.argAt(1); 	break;
			case BOR:
				*target = _data.argAt(0) | _data.argAt(1); 	break;
			case BXOR:
				*target = _data.argAt(0) ^ _data.argAt(1); 	break;
			default:
				break;
			}
			
			// logic
			target = _data.hasArg(2) ? _data.addrAt(2) : &flag;
			switch(command) {
			case LGR:
				*target = _data.argAt(0) > _data.argAt(1); 	break;
			case LLS:
				*target = _data.argAt(0) < _data.argAt(1); 	break;
			case LGE:
				*target = _data.argAt(0) >= _data.argAt(1); break;
			case LLE:
				*target = _data.argAt(0) <= _data.argAt(1); break;
			case LEQL:
				*target = _data.argAt(0) == _data.argAt(1); break;
			case LAND:
				*target = _data.argAt(0) && _data.argAt(1); break;
			case LOR:
				*target = _data.argAt(0) || _data.argAt(1); break;
			default:
				break;
			}
			
			// I/O
			target = _data.hasArg(0) ? _data.addrAt(0) : &flag;
			switch(command) {
			case RINT:
				scanf("%d", target);
				break;
			case RCH:
				*target = getchar();
				if (*target == '\r')
					*target = getchar();
				break;
			case WINT:
				param = _data.hasArg(0) ? _data.argAt(0) : val;
				if (_data.hasArg(0) && _data.addrAt(0) == &line)
					printf("%d", i);
				else
					printf("%d", param);
				break;
			case WCH:
				param = _data.hasArg(0) ? _data.argAt(0) : val;
				putchar(param);
				break;
			default:
				break;
			}
		}
		return 0;
	}
};

int main() {

	Ktx_Core vm;
	
	vm.exec();

    return 0;
}
```
