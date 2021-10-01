Welcome to the voice_conversion wiki!

changes:

1. Created a virtual environment
1.1 Switch to python3.8
1.2 Add pip
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3.8 get-pip.py
1.3. sudo apt-get install python3-dev

2. Install torch and torch vision directly from the official website.

python3.8 -m pip install torch==1.9.0+cu111 -f https://download.pytorch.org/whl/torch_stable.html

python3.8 -m pip install  torchvision==0.10.0+cu111  -f  https://download.pytorch.org/whl/torch_stable.html

comment out lines 9 and 10:
9:#torch==1.9.0+cu111 
10:#torchvision==0.10.0+cu111

3. Now you can install the requirements.
python3.8 -m pip install -r requirements.txt

4. Switch to CPU for testing:

change lines 74 to 76 to:

encoder.load_state_dict(torch.load("saved_models/%s/encoder_%02d.pth" % (opt.model_name, opt.epoch),map_location=torch.device('cpu')))
G_trg.load_state_dict(torch.load("saved_models/%s/G%s_%02d.pth" % (opt.model_name, opt.trg_id, opt.epoch),map_location=torch.device('cpu')))
if opt.src_id: G_src.load_state_dict(torch.load("saved_models/%s/G%s_%02d.pth" % (opt.model_name, opt.src_id, opt.epoch),map_location=torch.device('cpu')))