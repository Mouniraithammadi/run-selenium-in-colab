# Selenium in Google Colab

A minimal notebook that starts headless Chrome, opens Google, prints the page title, and closes the browser.

Open [colab.ipynb](colab.ipynb) in Google Colab and run the cells in order in a fresh runtime. The printed title confirms that Chrome loaded a page and Selenium could read it.

To test another page, change the address passed to `driver.get()`. Keep `driver.quit()` at the end to release the browser process.

[py.py](py.py) is a separate Python example using `webdriver_manager` for local driver setup.
