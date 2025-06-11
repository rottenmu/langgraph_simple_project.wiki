项目概述
langgraph_simple_project 是一个集成了多种功能的项目，主要围绕 LangGraph 框架展开，包含多智能体协作、长时记忆管理、自定义工具创建等功能，旨在通过 LangGraph 框架实现高效的智能交互和任务处理。
环境配置
依赖安装
项目的依赖信息记录在 requirements.txt 文件中。你可以使用以下命令安装所需的依赖：

bash
pip install -r requirements.txt
环境变量配置
项目使用 .env 文件来存储环境变量，示例内容如下：

plaintext
OPEN_API_KEY=sk-xxx
LANGSMITH_API_KEY=lsv2_sxxx
PYTHON_VERSION=3.11

请根据实际情况替换这些值。
主要功能模块
多智能体协作
项目中包含多个多智能体协作的示例，如航班和酒店预订系统。主要涉及以下文件：

prebuilts_agents/multi_agent/multi_agent_swarm2_simple.py
prebuilts_agents/multi_agent/multi_agent_swarm_simple.py
prebuilts_agents/multi_agent/multi_agent_handoff_simple.py
prebuilts_agents/multi_agent/multi_agent_supervisor2_simple.py
prebuilts_agents/multi_agent/multi_agent_supervisor_simple.py

这些文件展示了如何创建多个智能体，并通过工具调用和状态转移实现多智能体之间的协作。
长时记忆管理
长时记忆管理功能主要体现在以下文件中：

prebuilts_agents/memory/long-term-memory-write-simple.py
prebuilts_agents/memory/long-term-memory-read-simple.py
prebuilts_agents/memory/memory-read-in-tools-simple.py
prebuilts_agents/memory/langgraph_memory_simple.py
prebuilts_agents/memory/memory-write-in-tools-simple.py

这些文件演示了如何将用户信息保存到内存中，并在需要时读取和更新。
自定义工具创建
项目中提供了自定义工具的创建示例，如天气查询工具：

prebuilts_agents/custom_tools.py

你可以根据需要创建自己的工具，并将其集成到智能体中。
工作流管理
langgraph_framework/workflow_agent_simple.py 文件展示了如何使用 LangGraph 框架创建一个简单的工作流，包括笑话生成、检查和改进等步骤。
使用示例
多智能体航班和酒店预订
以下是一个简单的示例，展示如何使用多智能体进行航班和酒店预订：

python
运行
# 示例代码来自 prebuilts_agents/multi_agent/multi_agent_swarm_simple.py
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from langgraph_swarm import create_swarm, create_handoff_tool

transfer_to_hotel_assistant = create_handoff_tool(
    agent_name="hotel_assistant",
    description="Transfer user to the hotel-booking assistant."
)
transfer_to_flight_assistant = create_handoff_tool(
    agent_name="flight_assistant",
    description="Transfer user to the flight-booking assistant."
)

@tool
def book_hotel(hotel_name: str):
    """Book hotel """
    return f"Successfully booked a stay at {hotel_name}"

@tool
def book_flight(from_airport: str, to_airport: str):
    """book flight"""
    return f"Successfully booked a flight from {from_airport} to {to_airport}"

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

flight_assistant = create_react_agent(
    model=model,
    tools=[book_flight, transfer_to_hotel_assistant],
    prompt="You are a flight booking assistant",
    name="flight_assistant"
)
hotel_assistant = create_react_agent(
    model=model,
    tools=[book_hotel, transfer_to_flight_assistant],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

swarm = create_swarm(
    agents=[flight_assistant, hotel_assistant],
    default_active_agent="flight_assistant"
).compile()

for chunk in swarm.stream(
    {
        "messages": [
            {
                "role": "user",
                "content": "book a flight from BOS to JFK and a stay at McKittrick Hotel"
            }
        ]
    }
):
    print(chunk)
    print("\n")
长时记忆读写
以下是一个长时记忆读写的示例：

python
运行
# 示例代码来自 prebuilts_agents/memory/long-term-memory-write-simple.py
import os

from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langchain_core.runnables import RunnableConfig
from langchain_core.tools import tool
from langgraph.config import get_store
from langgraph.prebuilt import create_react_agent
from langgraph.store.memory import InMemoryStore
from typing_extensions import TypedDict

load_dotenv()

model = init_chat_model(
    model="qwen-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=os.getenv("OPEN_API_KEY")
)

store = InMemoryStore()

class UserInfo(TypedDict):
     name: str

@tool
def save_user_info (
        user_info: UserInfo,
        config:RunnableConfig
) -> str:
    """save user info """
    store = get_store()
    user_id = config["configurable"].get("user_id")
    store.put(("users",), user_id, user_info)
    return "Successfully saved user info"

agent = create_react_agent(
    model=model,
    tools=[save_user_info],
    store=store
)

result = agent.invoke(
    {"messages":[{"role":"user","content":"我的名字叫张三"}]},
    config={"configurable":{"user_id":"user_123"}}
)

print(store.get(("users",), "user_123").value)
print("********************")
for msg in result["messages"]:
    if isinstance(msg, AIMessage):
        print(msg.content)
总结
通过以上示例，你可以了解到 langgraph_simple_project 项目的主要功能和使用方法。你可以根据自己的需求对代码进行修改和扩展，以实现更复杂的功能。
rottenmu/langgraph_simple_project
README.md
请给该仓库生成一个wiki文档，包括，需要安装那些python依赖，模块介绍等
langgraph_simple_project 项目 Wiki
一、项目概述
langgraph_simple_project 是一个基于 LangGraph 框架构建的项目，集成了多智能体协作、长时记忆管理、自定义工具创建等多种功能，旨在利用智能体和工具实现高效的交互和任务处理。
二、环境配置
1. Python 版本要求
项目要求 Python 版本 >=3.11，可在 pyproject.toml 文件中查看相关配置：

toml
[
project
]
requires-python = ">=3.11"
2. 依赖安装
项目的依赖信息主要记录在 pyproject.toml 文件中，但当前 dependencies 部分为空，实际运行时可能需要根据代码中的导入语句安装相应的依赖，常见的依赖如下：

bash
pip install langchain langgraph langgraph_swarm langchain_openai langchain_tavily langchain_mcp_adapters mcp dotenv matplotlib

部分依赖在代码中使用，例如：

langchain：用于构建和管理语言模型相关的功能。
dotenv：用于加载环境变量。
matplotlib：用于绘制图形。
3. 环境变量配置
项目使用 .env 文件来存储环境变量，示例内容如下：

plaintext
OPEN_API_KEY=sk-xxx
LANGSMITH_API_KEY=lsv2_sxxx
PYTHON_VERSION=3.11

请根据实际情况替换这些值，其中 OPEN_API_KEY 通常是使用 OpenAI 兼容模型所需的 API 密钥。
三、主要模块介绍
1. 多智能体协作模块
主要文件位于 prebuilts_agents/multi_agent 目录下，包括 multi_agent_swarm2_simple.py、multi_agent_swarm_simple.py 等。这些文件展示了如何创建多个智能体，并通过工具调用和状态转移实现多智能体之间的协作，例如航班和酒店预订系统。

python
运行
# 示例代码 from multi_agent_swarm_simple.py
transfer_to_hotel_assistant = create_handoff_tool(
    agent_name="hotel_assistant",
    description="Transfer user to the hotel-booking assistant."
)
transfer_to_flight_assistant = create_handoff_tool(
    agent_name="flight_assistant",
    description="Transfer user to the flight-booking assistant."
)

flight_assistant = create_react_agent(
    model=model,
    tools=[book_flight, transfer_to_hotel_assistant],
    prompt="You are a flight booking assistant",
    name="flight_assistant"
)
hotel_assistant = create_react_agent(
    model=model,
    tools=[book_hotel, transfer_to_flight_assistant],
    prompt="You are a hotel booking assistant",
    name="hotel_assistant"
)

swarm = create_swarm(
    agents=[flight_assistant, hotel_assistant],
    default_active_agent="flight_assistant"
).compile()
2. 长时记忆管理模块
位于 prebuilts_agents/memory 目录下，包含 long-term-memory-write-simple.py、long-term-memory-read-simple.py 等文件。这些文件演示了如何将用户信息保存到内存中，并在需要时读取和更新。

python
运行
# 示例代码 from long-term-memory-write-simple.py
@tool
def save_user_info (
        user_info: UserInfo,
        config:RunnableConfig
) -> str:
    """save user info """
    store = get_store()
    user_id = config["configurable"].get("user_id")
    store.put(("users",), user_id, user_info)
    return "Successfully saved user info"

agent = create_react_agent(
    model=model,
    tools=[save_user_info],
    store=store
)

result = agent.invoke(
    {"messages":[{"role":"user","content":"我的名字叫张三"}]},
    config={"configurable":{"user_id":"user_123"}}
)
3. 自定义工具创建模块
prebuilts_agents/custom_tools.py 文件展示了如何创建自定义工具，例如天气查询工具。

python
运行
from langchain.tools import tool

@tool("search_weather")
def get_weather(city: str) -> str:
    """根据城市名称查询天气"""
    return f"{city}天气晴朗"

# 调用测试
print(get_weather.run("北京"))  # 输出: "北京天气晴朗"
4. 工作流管理模块
langgraph_framework/workflow_agent_simple.py 文件展示了如何使用 LangGraph 框架创建一个简单的工作流，包括笑话生成、检查和改进等步骤。

python
运行
def generic_joke(state: State):
    """First LLM call to generate initial joke """
    topic = state["topic"]
    msg = llm.invoke(f"Write a short joke about {topic}")
    return {"joke": msg.content}

def check_punchline(state: State):
    """Gate function to check if the joke has a punchline"""
    if "?" in state["joke"]  or "!" in state["joke"]:
        return "Pass"
    return "Fail"

workflow = StateGraph(State)
workflow.add_node("generic_joke",generic_joke)
workflow.add_conditional_edges("generic_joke", check_punchline, {"Fail": "improve_joke", "Pass": END})
四、使用示例
1. 多智能体航班和酒店预订
运行 prebuilts_agents/multi_agent/multi_agent_swarm_simple.py 文件中的代码，可实现多智能体协作完成航班和酒店预订任务。

bash
python prebuilts_agents/multi_agent/multi_agent_swarm_simple.py
2. 长时记忆读写
运行 prebuilts_agents/memory/long-term-memory-write-simple.py 和 prebuilts_agents/memory/long-term-memory-read-simple.py 文件中的代码，可进行长时记忆的读写操作。

bash
python prebuilts_agents/memory/long-term-memory-write-simple.py
python prebuilts_agents/memory/long-term-memory-read-simple.py
3. 自定义工具调用
运行 prebuilts_agents/custom_tools.py 文件中的代码，可测试自定义的天气查询工具。

bash
python prebuilts_agents/custom_tools.py

五、注意事项
请确保在运行代码前正确配置 .env 文件中的环境变量。
部分代码中使用了 async 和 await 关键字，需要使用 asyncio 来运行异步函数。
项目中的一些工具和功能可能依赖外部服务，如 TavilySearch 可能需要有效的 API 密钥。