"""
Name: Geo_Naming_Check_Tool.py

Author: Martin Lee
Created: 2022
Show: MAW
System: Frankenstein
Last Updated: 7 Oct 2022

Check Geo Naming from modeling team.

"""




import maya.cmds as mc
import string
import logging
import json

#Side _ RootName _ Arbitrary _ Segment _ Functionality _ Suffix

def log(message):
    print("{0} {1} {0}".format("=" * 6, message))

def get_all_geo():
    all_trans = mc.ls(typ="transform", g=True)
    all_obj = [node for node in all_trans if node.endswith("_Geo") or node.endswith("_geo")]
    return all_obj

def remove_namespace(name):
    return  name.split(":")[-1]

def json_reader(path):
    with open(path, 'r') as file_data:
        #content = file_data.read()
        data = json.load(file_data)
        return data

def capitalize_checker(geo_name):
    wrong_counter = 0
    terms = geo_name.split("_")
    for term in terms:
        if term[0].isupper() == False:
            wrong_counter+=1
    if wrong_counter > 0:
        return geo_name
    else:
        return None

def spelling_checker(geo_name, vocabulary_data):
    wrong_counter = 0
    terms = geo_name.split("_")
    #print(vocabulary_data)
    [terms.remove(ffix) for ffix in ('L','R','C','Geo') if ffix in terms]
    for term in terms:
        term = str(term.lower())
        first_letter = term[0]
        if term not in vocabulary_data[first_letter]:
            wrong_counter+=1
    if wrong_counter > 0:
        return geo_name
    else:
        return None

def run():
    ## GET ALL GEO.
    all_obj = get_all_geo()

    # Remove name space.
    all_geo_list = []
    for name in all_obj:
        all_geo_list.append(remove_namespace(name))

    ## START CHECKING.
    # Check cap.
    cap_error_list = []
    for geo in all_geo_list:
        cap_error_result = capitalize_checker(geo)
        if cap_error_result != None:
            cap_error_list.append(cap_error_result)
    # Print out result.
    if cap_error_list == []:
        logging.getLogger(__name__).info("Capitalize Checking Stage...")
        log("All good in this stage!!!")
    else:
        logging.getLogger(__name__).error("Capitalize Checking Stage...")
        [log(geo) for geo in cap_error_list]
    log("/////End of Capitalize Checking Stage/////")
    # Check spelling.
    #*:\Pipeline\martinle\dev\git_repo\MAW\maw_scripts\tools\checks\Geo_Naming_Check\Geo_Naming_Data.json
    vocabulary_data = json_reader('/'.join(__file__.split("\\")[0:-1])+"/Geo_Naming_Data.json")
    vocab_error_list = []
    for geo in all_geo_list:
        vocab_error_result = spelling_checker(geo, vocabulary_data)
        if vocab_error_result != None:
            cap_error_list.append(vocab_error_result)
    # Print out result.
    if cap_error_list == []:
        logging.getLogger(__name__).info("Vocabulary Checking Stage...")
        log("All good in this stage!!!")
    else:
        logging.getLogger(__name__).error("Vocabulary Checking Stage...")
        logging.getLogger(__name__).info("These are the object that may have issue in it, please check the spelling...")
        [log(geo) for geo in cap_error_list]
        logging.getLogger(__name__).info("If all looks ok or just the tense different, ignore this error.")
        log("/////End of Vocabulary Checking Stage/////")
