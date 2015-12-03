Welcome to the libdar-python wiki!

http://dar.linux.free.fr/doc/api_tutorial.html

Инициализация

`from libdar import libdar`

**Методы**

`libdar.get_version_noexcept(True)` - инициализировать и получить версию библиотеки. Возвращает кортеж (major, medium, minor)

Пример создания диалога.
<pre>
def x_warning_callback(a, cnt):
	cnt.append(a)

def x_answer_callback(a, cnt):
	cnt.append(a)
	return True

def x_string_callback(a, echo, cnt):
	return ""

def x_secu_string_callback(a, echo, cnt):
	return ""

dialog = libdar.user_interaction_callback( x_warning_callback,
				x_answer_callback,
				x_string_callback,
				x_secu_string_callback,
				object_pyhton)

# для подстановку в функциях
libdar.CastToUser_iteraction(dialog)
</pre>

**Исключения**
- RuntimeError as e: В e строка с ошибкой